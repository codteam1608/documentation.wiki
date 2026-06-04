```
-- ============================================================
-- WMS PLUGIN — DATABASE SCHEMA
-- Plugin: wp_wms_* (Warehouse Management System)
-- Engine: InnoDB | Charset: utf8mb4_unicode_ci
-- Tương thích: WordPress 6.x + WooCommerce 8.x + MySQL 5.7 / 8.x
-- Version: 2.0 — Đã sửa 4 lỗi nghiêm trọng + bổ sung 3 bảng
-- ============================================================

SET FOREIGN_KEY_CHECKS = 0;
SET SQL_MODE = 'STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO';

-- ============================================================
-- 1. wp_wms_agents (Đại lý)
-- FIX: Thêm blocked_at, blocked_by; đổi status sang ENUM; thêm email UNIQUE
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_agents` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `user_id`           BIGINT UNSIGNED     NULL     DEFAULT NULL      COMMENT 'wp_users.ID nếu đại lý có WP account',
    `name`              VARCHAR(255)        NOT NULL,
    `phone`             VARCHAR(20)         NOT NULL,
    `email`             VARCHAR(255)        NULL     DEFAULT NULL,
    `address`           TEXT                NULL     DEFAULT NULL,
    `credit_limit`      DECIMAL(15,2)       NOT NULL DEFAULT 0.00,
    `credit_days`       SMALLINT UNSIGNED   NOT NULL DEFAULT 30        COMMENT 'Thời hạn thanh toán riêng (0 = dùng setting mặc định)',
    `status`            ENUM('active','blocked','inactive')
                                            NOT NULL DEFAULT 'active',
    `block_reason`      TEXT                NULL     DEFAULT NULL,
    `blocked_at`        DATETIME            NULL     DEFAULT NULL,      -- FIX: thêm mới
    `blocked_by`        BIGINT UNSIGNED     NULL     DEFAULT NULL,      -- FIX: thêm mới (wp_users.ID)
    `notes`             TEXT                NULL     DEFAULT NULL,
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    `created_by`        BIGINT UNSIGNED     NULL     DEFAULT NULL      COMMENT 'wp_users.ID',

    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_phone`  (`phone`),
    UNIQUE KEY `uq_email`  (`email`),                                  -- FIX: thêm UNIQUE
    KEY `idx_status`       (`status`),
    KEY `idx_name`         (`name`),
    KEY `idx_user_id`      (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Danh sách đại lý';

-- ============================================================
-- 2. wp_wms_product_batches (Lô sản phẩm)
-- FIX: Thêm location, is_quarantine, quarantine_reason, status
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_product_batches` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `product_id`        BIGINT UNSIGNED     NOT NULL                   COMMENT 'wp_posts.ID (WooCommerce product)',
    `batch_number`      VARCHAR(50)         NOT NULL,
    `manufacture_date`  DATE                NULL     DEFAULT NULL,
    `expiry_date`       DATE                NOT NULL,
    `location`          VARCHAR(50)         NULL     DEFAULT NULL,      -- FIX: vị trí kệ (VD: KHO-A1, R12-S03)
    `is_quarantine`     TINYINT(1)          NOT NULL DEFAULT 0,         -- FIX: cờ kiểm dịch
    `quarantine_reason` TEXT                NULL     DEFAULT NULL,      -- FIX: lý do kiểm dịch
    `status`            ENUM('active','depleted','expired','quarantine')
                                            NOT NULL DEFAULT 'active', -- FIX: trạng thái lô
    `supplier`          VARCHAR(255)        NULL     DEFAULT NULL,
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `created_by`        BIGINT UNSIGNED     NULL     DEFAULT NULL,

    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_product_batch`  (`product_id`, `batch_number`),
    KEY `idx_product_id`           (`product_id`),
    KEY `idx_expiry_date`          (`expiry_date`),
    KEY `idx_status`               (`status`),
    KEY `idx_is_quarantine`        (`is_quarantine`),
    KEY `idx_product_fefo`         (`product_id`, `expiry_date`, `status`) -- FEFO composite index
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Lô hàng trong kho (đơn vị FEFO)';

-- Trigger: không cho nhập lô đã quá hạn
DELIMITER //
CREATE TRIGGER `trg_batch_expiry_check`
BEFORE INSERT ON `wp_wms_product_batches`
FOR EACH ROW
BEGIN
    IF NEW.expiry_date <= CURDATE() THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Không thể nhập lô đã quá hạn sử dụng';
    END IF;
END//
DELIMITER ;

-- ============================================================
-- 3. wp_wms_inventory (Tồn kho thực tế)
-- FIX: quantity INT → DECIMAL(10,2); thêm allocated, available (virtual column)
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_inventory` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `product_id`        BIGINT UNSIGNED     NOT NULL,
    `batch_id`          BIGINT UNSIGNED     NOT NULL,
    `quantity`          DECIMAL(10,2)       NOT NULL DEFAULT 0.00,     -- FIX: INT → DECIMAL
    `allocated`         DECIMAL(10,2)       NOT NULL DEFAULT 0.00,     -- FIX: thêm cột trọng yếu
    `available`         DECIMAL(10,2)       GENERATED ALWAYS AS (`quantity` - `allocated`) VIRTUAL
                                                                       COMMENT 'Khả dụng = tồn - đã phân bổ',
    `updated_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_product_batch`  (`product_id`, `batch_id`),
    KEY `idx_product_id`           (`product_id`),
    KEY `idx_batch_id`             (`batch_id`),
    KEY `idx_quantity`             (`quantity`),

    CONSTRAINT `fk_inv_product`    FOREIGN KEY (`product_id`) REFERENCES `wp_posts`(`ID`)               ON DELETE RESTRICT,
    CONSTRAINT `fk_inv_batch`      FOREIGN KEY (`batch_id`)   REFERENCES `wp_wms_product_batches`(`id`) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Tồn kho thực tế theo lô. available = quantity - allocated';

-- Trigger: không để allocated > quantity
DELIMITER //
CREATE TRIGGER `trg_inventory_allocated_check`
BEFORE UPDATE ON `wp_wms_inventory`
FOR EACH ROW
BEGIN
    IF NEW.allocated > NEW.quantity THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'allocated không được vượt quá quantity';
    END IF;
    IF NEW.quantity < 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'quantity không được âm';
    END IF;
END//
DELIMITER ;

-- ============================================================
-- 4. wp_wms_virtual_inventory (Kho ảo đại lý / hàng ký gửi)
-- FIX: Sửa UNIQUE KEY sai logic; quantity INT → DECIMAL; thêm status
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_virtual_inventory` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `product_id`        BIGINT UNSIGNED     NOT NULL,
    `agent_id`          BIGINT UNSIGNED     NOT NULL,
    `batch_id`          BIGINT UNSIGNED     NOT NULL,
    `order_id`          BIGINT UNSIGNED     NULL     DEFAULT NULL      COMMENT 'wp_posts.ID đơn xuất ký gửi',
    `quantity_sent`     DECIMAL(10,2)       NOT NULL DEFAULT 0.00,     -- FIX: INT → DECIMAL; đổi tên rõ hơn
    `quantity_remaining`DECIMAL(10,2)       NOT NULL DEFAULT 0.00,     -- FIX: thêm còn lại
    `unit_price`        DECIMAL(15,2)       NOT NULL DEFAULT 0.00      COMMENT 'Giá tính khi chốt sổ',
    `sent_date`         DATE                NOT NULL,
    `status`            ENUM('active','partially_settled','fully_settled','returned')
                                            NOT NULL DEFAULT 'active',
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY (`id`),
    -- FIX: bỏ UNIQUE (product_id, agent_id, batch_id) sai logic
    -- Thêm unique theo từng đơn xuất để idempotent sync
    UNIQUE KEY `uq_order_product_batch` (`order_id`, `product_id`, `batch_id`),
    KEY `idx_agent_id`             (`agent_id`),
    KEY `idx_product_id`           (`product_id`),
    KEY `idx_batch_id`             (`batch_id`),
    KEY `idx_status`               (`status`),
    KEY `idx_agent_product_status` (`agent_id`, `product_id`, `status`),

    CONSTRAINT `fk_vi_agent`       FOREIGN KEY (`agent_id`)   REFERENCES `wp_wms_agents`(`id`)          ON DELETE RESTRICT,
    CONSTRAINT `fk_vi_product`     FOREIGN KEY (`product_id`) REFERENCES `wp_posts`(`ID`)               ON DELETE RESTRICT,
    CONSTRAINT `fk_vi_batch`       FOREIGN KEY (`batch_id`)   REFERENCES `wp_wms_product_batches`(`id`) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Kho ảo hàng ký gửi tại đại lý';

-- ============================================================
-- 5. wp_wms_order_metadata (Metadata bổ sung cho đơn WooCommerce)
-- FIX: Thêm order_code, export_type; đổi wms_status sang ENUM
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_order_metadata` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `order_id`          BIGINT UNSIGNED     NOT NULL                   COMMENT 'wp_posts.ID của đơn WooCommerce',
    `order_code`        VARCHAR(20)         NOT NULL                   COMMENT 'Mã nội bộ: DH + YYYYMMDD + seq',  -- FIX: thêm mới
    `agent_id`          BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `export_type`       ENUM('sale','consignment')
                                            NOT NULL DEFAULT 'sale',   -- FIX: thêm mới — phân biệt bán/ký gửi
    `wms_status`        ENUM('pending_approval','approved','exported','in_delivery','delivered','cancelled')
                                            NOT NULL DEFAULT 'pending_approval', -- FIX: ENUM thay VARCHAR
    `discount_amount`   DECIMAL(15,2)       NOT NULL DEFAULT 0.00,
    `discount_program_id` BIGINT UNSIGNED   NULL     DEFAULT NULL,
    `approved_by`       BIGINT UNSIGNED     NULL     DEFAULT NULL      COMMENT 'wp_users.ID',
    `approved_at`       DATETIME            NULL     DEFAULT NULL,
    `exported_by`       BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `exported_at`       DATETIME            NULL     DEFAULT NULL,
    `in_transit_at`     DATETIME            NULL     DEFAULT NULL,
    `delivered_at`      DATETIME            NULL     DEFAULT NULL,
    `delivered_by`      BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `cancelled_by`      BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `cancelled_at`      DATETIME            NULL     DEFAULT NULL,
    `cancel_reason`     TEXT                NULL     DEFAULT NULL,
    `note`              TEXT                NULL     DEFAULT NULL,
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    `created_by`        BIGINT UNSIGNED     NULL     DEFAULT NULL,

    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_order_id`       (`order_id`),
    UNIQUE KEY `uq_order_code`     (`order_code`),                     -- FIX: unique code nội bộ
    KEY `idx_agent_id`             (`agent_id`),
    KEY `idx_wms_status`           (`wms_status`),
    KEY `idx_export_type`          (`export_type`),
    KEY `idx_created_at`           (`created_at`),

    CONSTRAINT `fk_om_order`       FOREIGN KEY (`order_id`)  REFERENCES `wp_posts`(`ID`)      ON DELETE CASCADE,
    CONSTRAINT `fk_om_agent`       FOREIGN KEY (`agent_id`)  REFERENCES `wp_wms_agents`(`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Metadata WMS cho đơn hàng WooCommerce';

-- ============================================================
-- 6. wp_wms_order_items_metadata (Metadata từng dòng đơn)
-- Giữ nguyên, chỉ thêm snapshot fields
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_order_items_metadata` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `order_item_id`     BIGINT UNSIGNED     NOT NULL                   COMMENT 'wp_woocommerce_order_items.order_item_id',
    `batch_id`          BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `batch_number`      VARCHAR(50)         NULL     DEFAULT NULL      COMMENT 'Snapshot mã lô khi xuất',
    `expiry_date`       DATE                NULL     DEFAULT NULL      COMMENT 'Snapshot HSD khi xuất',
    `quantity_ordered`  DECIMAL(10,2)       NOT NULL DEFAULT 0.00,
    `quantity_exported` DECIMAL(10,2)       NOT NULL DEFAULT 0.00,
    `unit_price`        DECIMAL(15,2)       NOT NULL,
    `discount`          DECIMAL(15,2)       NOT NULL DEFAULT 0.00,
    `subtotal`          DECIMAL(15,2)       NOT NULL,
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_order_item_id`  (`order_item_id`),
    KEY `idx_batch_id`             (`batch_id`),

    CONSTRAINT `fk_oim_batch`      FOREIGN KEY (`batch_id`) REFERENCES `wp_wms_product_batches`(`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Chi tiết từng dòng hàng trong đơn';

-- ============================================================
-- 7. wp_wms_credit_ledger (Sổ công nợ)
-- FIX: Bỏ balance_after (race condition); thêm is_overdue; dùng ENUM
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_credit_ledger` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `agent_id`          BIGINT UNSIGNED     NOT NULL,
    `transaction_type`  ENUM('invoice','payment','return','settlement')
                                            NOT NULL,                  -- FIX: ENUM thay VARCHAR + trigger
    `reference_type`    VARCHAR(50)         NULL     DEFAULT NULL      COMMENT 'order / consignment_settlement / return_order',
    `reference_id`      BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `amount`            DECIMAL(15,2)       NOT NULL                   COMMENT 'Dương = tăng nợ, Âm = giảm nợ',
    `due_date`          DATE                NULL     DEFAULT NULL,
    `is_overdue`        TINYINT(1)          NOT NULL DEFAULT 0,         -- FIX: thêm cờ quá hạn cho cron + UI
    `payment_method`    VARCHAR(20)         NULL     DEFAULT NULL      COMMENT 'cash / transfer (chỉ dùng với payment)',
    -- FIX: ĐÃ XÓA balance_after — tính bằng SUM(amount) WHERE agent_id = ? để tránh race condition
    `note`              TEXT                NULL     DEFAULT NULL,
    `created_by`        BIGINT UNSIGNED     NULL     DEFAULT NULL      COMMENT 'wp_users.ID',
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (`id`),
    KEY `idx_agent_id`             (`agent_id`),
    KEY `idx_transaction_type`     (`transaction_type`),
    KEY `idx_due_date`             (`due_date`),
    KEY `idx_is_overdue`           (`is_overdue`),
    KEY `idx_created_at`           (`created_at` DESC),
    KEY `idx_agent_due`            (`agent_id`, `due_date`),
    KEY `idx_reference`            (`reference_type`, `reference_id`),

    CONSTRAINT `fk_cl_agent`       FOREIGN KEY (`agent_id`) REFERENCES `wp_wms_agents`(`id`) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Sổ cái công nợ — immutable, chỉ INSERT. Tổng nợ = SUM(amount)';

-- Trigger: kiểm tra logic amount theo type
DELIMITER //
CREATE TRIGGER `trg_credit_amount_check`
BEFORE INSERT ON `wp_wms_credit_ledger`
FOR EACH ROW
BEGIN
    IF NEW.transaction_type IN ('invoice', 'settlement') AND NEW.amount <= 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'invoice/settlement phải có amount > 0';
    END IF;
    IF NEW.transaction_type IN ('payment', 'return') AND NEW.amount >= 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'payment/return phải có amount < 0';
    END IF;
END//
DELIMITER ;

-- ============================================================
-- 8. wp_wms_return_orders (Phiếu trả hàng — header)
-- Giữ nguyên cấu trúc, chỉ đổi status sang ENUM
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_return_orders` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `order_number`      VARCHAR(20)         NOT NULL                   COMMENT 'Mã phiếu: TH + YYYYMMDD + seq',
    `agent_id`          BIGINT UNSIGNED     NOT NULL,
    `original_order_id` BIGINT UNSIGNED     NULL     DEFAULT NULL      COMMENT 'wp_posts.ID đơn gốc',
    `status`            ENUM('pending','received','cancelled')
                                            NOT NULL DEFAULT 'pending',
    `total_value`       DECIMAL(15,2)       NOT NULL DEFAULT 0.00,
    `note`              TEXT                NULL     DEFAULT NULL,
    `received_by`       BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `received_at`       DATETIME            NULL     DEFAULT NULL,
    `cancelled_by`      BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `cancelled_at`      DATETIME            NULL     DEFAULT NULL,
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    `created_by`        BIGINT UNSIGNED     NULL     DEFAULT NULL,

    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_order_number`   (`order_number`),
    KEY `idx_agent_id`             (`agent_id`),
    KEY `idx_status`               (`status`),

    CONSTRAINT `fk_ro_agent`       FOREIGN KEY (`agent_id`) REFERENCES `wp_wms_agents`(`id`) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Phiếu trả hàng (header)';

-- ============================================================
-- 9. wp_wms_return_items (Chi tiết trả hàng)
-- FIX: quantity INT → DECIMAL
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_return_items` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `return_order_id`   BIGINT UNSIGNED     NOT NULL,
    `product_id`        BIGINT UNSIGNED     NOT NULL,
    `batch_id`          BIGINT UNSIGNED     NOT NULL,
    `quantity`          DECIMAL(10,2)       NOT NULL,                  -- FIX: INT → DECIMAL
    `reason`            ENUM('expired','damaged','slow_moving','other')
                                            NOT NULL,
    `unit_value`        DECIMAL(15,2)       NOT NULL,
    `subtotal`          DECIMAL(15,2)       NOT NULL,
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (`id`),
    KEY `idx_return_order_id`      (`return_order_id`),
    KEY `idx_product_id`           (`product_id`),
    KEY `idx_batch_id`             (`batch_id`),

    CONSTRAINT `fk_ri_order`       FOREIGN KEY (`return_order_id`) REFERENCES `wp_wms_return_orders`(`id`) ON DELETE CASCADE,
    CONSTRAINT `fk_ri_product`     FOREIGN KEY (`product_id`)      REFERENCES `wp_posts`(`ID`)             ON DELETE RESTRICT,
    CONSTRAINT `fk_ri_batch`       FOREIGN KEY (`batch_id`)        REFERENCES `wp_wms_product_batches`(`id`) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Chi tiết từng dòng phiếu trả hàng';

-- ============================================================
-- 10. wp_wms_inventory_log (Nhật ký biến động kho)
-- FIX: quantity_change INT → DECIMAL; thêm quantity_before; mở rộng change_type
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_inventory_log` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `product_id`        BIGINT UNSIGNED     NOT NULL,
    `batch_id`          BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `change_type`       ENUM('import','export','adjustment','return_received','allocation','deallocation')
                                            NOT NULL,                  -- FIX: thêm allocation, deallocation
    `quantity_before`   DECIMAL(10,2)       NOT NULL,                  -- FIX: thêm mới — cần để reconstruct history
    `quantity_change`   DECIMAL(10,2)       NOT NULL,                  -- FIX: INT → DECIMAL (+ hoặc -)
    `quantity_after`    DECIMAL(10,2)       NOT NULL,                  -- FIX: INT → DECIMAL
    `reference_type`    VARCHAR(50)         NULL     DEFAULT NULL,
    `reference_id`      BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `note`              TEXT                NULL     DEFAULT NULL,
    `created_by`        BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (`id`),
    KEY `idx_product_id`           (`product_id`),
    KEY `idx_batch_id`             (`batch_id`),
    KEY `idx_change_type`          (`change_type`),
    KEY `idx_created_at`           (`created_at` DESC),
    KEY `idx_reference`            (`reference_type`, `reference_id`),

    CONSTRAINT `fk_il_product`     FOREIGN KEY (`product_id`) REFERENCES `wp_posts`(`ID`)               ON DELETE RESTRICT,
    CONSTRAINT `fk_il_batch`       FOREIGN KEY (`batch_id`)   REFERENCES `wp_wms_product_batches`(`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Nhật ký biến động kho — immutable, chỉ INSERT';

-- ============================================================
-- 11. wp_wms_discount_programs (Chương trình chiết khấu)
-- Giữ nguyên, đổi sang ENUM
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_discount_programs` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `name`              VARCHAR(255)        NOT NULL,
    `description`       TEXT                NULL     DEFAULT NULL,
    `discount_type`     ENUM('percent','fixed')
                                            NOT NULL DEFAULT 'percent',
    `discount_value`    DECIMAL(10,2)       NOT NULL,
    `product_scope`     ENUM('all','specific')
                                            NOT NULL DEFAULT 'all',
    `agent_scope`       ENUM('all','specific')
                                            NOT NULL DEFAULT 'all',
    `start_date`        DATE                NOT NULL,
    `end_date`          DATE                NOT NULL,
    `status`            ENUM('active','inactive','expired')
                                            NOT NULL DEFAULT 'active',
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    `created_by`        BIGINT UNSIGNED     NULL     DEFAULT NULL,

    PRIMARY KEY (`id`),
    KEY `idx_status`               (`status`),
    KEY `idx_dates`                (`start_date`, `end_date`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Chương trình chiết khấu / khuyến mãi';

-- ============================================================
-- 12. wp_wms_discount_products (Sản phẩm áp dụng chiết khấu — M:N)
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_discount_products` (
    `program_id`        BIGINT UNSIGNED     NOT NULL,
    `product_id`        BIGINT UNSIGNED     NOT NULL,

    PRIMARY KEY (`program_id`, `product_id`),

    CONSTRAINT `fk_dp_program`     FOREIGN KEY (`program_id`) REFERENCES `wp_wms_discount_programs`(`id`) ON DELETE CASCADE,
    CONSTRAINT `fk_dp_product`     FOREIGN KEY (`product_id`) REFERENCES `wp_posts`(`ID`)                 ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Sản phẩm thuộc chương trình chiết khấu (M:N)';

-- ============================================================
-- 13. wp_wms_discount_agents (Đại lý áp dụng chiết khấu — M:N)
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_discount_agents` (
    `program_id`        BIGINT UNSIGNED     NOT NULL,
    `agent_id`          BIGINT UNSIGNED     NOT NULL,

    PRIMARY KEY (`program_id`, `agent_id`),

    CONSTRAINT `fk_da_program`     FOREIGN KEY (`program_id`) REFERENCES `wp_wms_discount_programs`(`id`) ON DELETE CASCADE,
    CONSTRAINT `fk_da_agent`       FOREIGN KEY (`agent_id`)   REFERENCES `wp_wms_agents`(`id`)            ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Đại lý thuộc chương trình chiết khấu (M:N)';

-- ============================================================
-- 14. wp_wms_settings (Cài đặt plugin)
-- FIX: Thêm setting_type; bổ sung expiry_warning_days
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_settings` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `setting_key`       VARCHAR(100)        NOT NULL,
    `setting_value`     TEXT                NOT NULL,
    `setting_type`      ENUM('string','integer','boolean','decimal')
                                            NOT NULL DEFAULT 'string', -- FIX: type để validate & cast
    `description`       TEXT                NULL     DEFAULT NULL,
    `updated_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    `updated_by`        BIGINT UNSIGNED     NULL     DEFAULT NULL,

    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_setting_key`    (`setting_key`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Cài đặt plugin (key-value store với type)';

-- Dữ liệu mặc định (đầy đủ hơn bản gốc)
INSERT INTO `wp_wms_settings` (`setting_key`, `setting_value`, `setting_type`, `description`) VALUES
    ('default_credit_days',         '30',  'integer', 'Thời hạn thanh toán mặc định (ngày)'),
    ('warning_days_before_due',     '7',   'integer', 'Cảnh báo sắp đến hạn (ngày)'),
    ('credit_limit_warning_pct',    '90',  'integer', 'Ngưỡng cảnh báo hạn mức (%)'),
    ('auto_block_over_limit',       'yes', 'boolean', 'Tự động chặn khi vượt hạn mức'),
    ('expiry_warning_days',         '90',  'integer', 'Cảnh báo lô sắp hết hạn trong N ngày'),  -- FIX: thêm mới
    ('expiry_critical_days',        '30',  'integer', 'Cảnh báo nguy kịch (đỏ) trong N ngày'),  -- FIX: thêm mới
    ('order_code_prefix',           'DH',  'string',  'Prefix mã đơn hàng nội bộ'),
    ('return_code_prefix',          'TH',  'string',  'Prefix mã phiếu trả hàng'),
    ('settlement_code_prefix',      'CS',  'string',  'Prefix mã phiếu chốt sổ')
ON DUPLICATE KEY UPDATE `setting_value` = VALUES(`setting_value`);

-- ============================================================
-- 15. wp_wms_consignment_settlements (Chốt sổ ký gửi) — BỔ SUNG MỚI
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_consignment_settlements` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `settlement_code`   VARCHAR(20)         NOT NULL                   COMMENT 'CS + YYYYMMDD + seq',
    `virtual_inventory_id` BIGINT UNSIGNED  NOT NULL,
    `agent_id`          BIGINT UNSIGNED     NOT NULL,
    `quantity_sold`     DECIMAL(10,2)       NOT NULL                   COMMENT 'Số lượng đại lý đã bán (admin nhập)',
    `quantity_returned` DECIMAL(10,2)       NOT NULL DEFAULT 0.00      COMMENT 'Số lượng trả về kho',
    `unit_price`        DECIMAL(15,2)       NOT NULL                   COMMENT 'Giá áp dụng khi chốt',
    `total_debt_added`  DECIMAL(15,2)       NOT NULL                   COMMENT '= quantity_sold × unit_price',
    `due_date`          DATE                NOT NULL                   COMMENT 'Ngày đến hạn thanh toán',
    `notes`             TEXT                NULL     DEFAULT NULL,
    `settled_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `settled_by`        BIGINT UNSIGNED     NOT NULL                   COMMENT 'wp_users.ID',

    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_settlement_code` (`settlement_code`),
    KEY `idx_agent_id`              (`agent_id`),
    KEY `idx_virtual_inventory_id`  (`virtual_inventory_id`),
    KEY `idx_settled_at`            (`settled_at`),

    CONSTRAINT `fk_cs_vi`          FOREIGN KEY (`virtual_inventory_id`) REFERENCES `wp_wms_virtual_inventory`(`id`) ON DELETE RESTRICT,
    CONSTRAINT `fk_cs_agent`       FOREIGN KEY (`agent_id`)             REFERENCES `wp_wms_agents`(`id`)           ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Phiếu chốt sổ ký gửi — ghi nhận đại lý đã bán bao nhiêu';

-- Trigger: validate quantity_sold + quantity_returned <= quantity_sent
DELIMITER //
CREATE TRIGGER `trg_settlement_qty_check`
BEFORE INSERT ON `wp_wms_consignment_settlements`
FOR EACH ROW
BEGIN
    DECLARE v_remaining DECIMAL(10,2);
    SELECT quantity_remaining INTO v_remaining
    FROM wp_wms_virtual_inventory
    WHERE id = NEW.virtual_inventory_id;

    IF (NEW.quantity_sold + NEW.quantity_returned) > v_remaining THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Tổng số lượng chốt vượt quá số lượng còn lại tại đại lý';
    END IF;

    IF NEW.total_debt_added != ROUND(NEW.quantity_sold * NEW.unit_price, 2) THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'total_debt_added phải bằng quantity_sold × unit_price';
    END IF;
END//
DELIMITER ;

-- ============================================================
-- 16. wp_wms_audit_logs (Nhật ký kiểm toán) — BỔ SUNG MỚI
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_audit_logs` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `user_id`           BIGINT UNSIGNED     NOT NULL                   COMMENT 'wp_users.ID',
    `user_name`         VARCHAR(255)        NOT NULL                   COMMENT 'Snapshot tên user tại thời điểm hành động',
    `action`            VARCHAR(100)        NOT NULL                   COMMENT 'VD: order.approve, inventory.export, agent.block',
    `module`            VARCHAR(50)         NOT NULL                   COMMENT 'order|inventory|agent|debt|setting|consignment',
    `entity_type`       VARCHAR(50)         NOT NULL                   COMMENT 'order|batch|agent|...',
    `entity_id`         BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `before_data`       JSON                NULL     DEFAULT NULL      COMMENT 'Snapshot JSON trước thay đổi',
    `after_data`        JSON                NULL     DEFAULT NULL      COMMENT 'Snapshot JSON sau thay đổi',
    `ip_address`        VARCHAR(45)         NULL     DEFAULT NULL      COMMENT 'IPv4 hoặc IPv6',
    `user_agent`        TEXT                NULL     DEFAULT NULL,
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (`id`),
    KEY `idx_user_id`              (`user_id`),
    KEY `idx_module`               (`module`),
    KEY `idx_action`               (`action`),
    KEY `idx_entity`               (`entity_type`, `entity_id`),
    KEY `idx_created_at`           (`created_at` DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Audit log toàn hệ thống — immutable, chỉ INSERT, giữ >= 2 năm';

-- ============================================================
-- 17. wp_wms_notifications (Thông báo nội bộ) — BỔ SUNG MỚI
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_notifications` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `type`              ENUM('overdue_debt','near_due','credit_warning','expiry_warning','low_stock','system')
                                            NOT NULL,
    `severity`          ENUM('info','warning','critical')
                                            NOT NULL DEFAULT 'info',
    `title`             VARCHAR(255)        NOT NULL,
    `message`           TEXT                NOT NULL,
    `entity_type`       VARCHAR(50)         NULL     DEFAULT NULL      COMMENT 'agent|batch|product',
    `entity_id`         BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `link`              VARCHAR(500)        NULL     DEFAULT NULL      COMMENT 'URL điều hướng khi click',
    `is_read`           TINYINT(1)          NOT NULL DEFAULT 0,
    `read_at`           DATETIME            NULL     DEFAULT NULL,
    `read_by`           BIGINT UNSIGNED     NULL     DEFAULT NULL,
    `expires_at`        DATETIME            NULL     DEFAULT NULL      COMMENT 'Tự ẩn sau thời điểm này',
    `created_at`        DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (`id`),
    KEY `idx_type`                 (`type`),
    KEY `idx_severity`             (`severity`),
    KEY `idx_is_read`              (`is_read`),
    KEY `idx_created_at`           (`created_at` DESC),
    KEY `idx_entity`               (`entity_type`, `entity_id`),
    KEY `idx_expires_at`           (`expires_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Thông báo nội bộ — cron job tạo, admin đọc/xoá';

-- ============================================================
-- 18. wp_wms_wc_sync_log (Log đồng bộ WooCommerce)
-- ============================================================
CREATE TABLE IF NOT EXISTS `wp_wms_wc_sync_log` (
    `id`                BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    `sync_type`         ENUM('order','product','customer')
                                            NOT NULL,
    `status`            ENUM('success','partial','failed')
                                            NOT NULL,
    `records_processed` INT UNSIGNED        NOT NULL DEFAULT 0,
    `records_created`   INT UNSIGNED        NOT NULL DEFAULT 0,
    `records_updated`   INT UNSIGNED        NOT NULL DEFAULT 0,
    `records_failed`    INT UNSIGNED        NOT NULL DEFAULT 0,
    `error_details`     JSON                NULL     DEFAULT NULL,
    `started_at`        DATETIME            NOT NULL,
    `completed_at`      DATETIME            NULL     DEFAULT NULL,
    `triggered_by`      ENUM('cron','manual')
                                            NOT NULL DEFAULT 'cron',

    PRIMARY KEY (`id`),
    KEY `idx_sync_type`            (`sync_type`),
    KEY `idx_started_at`           (`started_at` DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
  COMMENT='Log đồng bộ WooCommerce ↔ WMS';

-- ============================================================
-- CRON JOB QUERIES — Tham khảo cho developer
-- ============================================================

-- [1] Đánh dấu lô quá hạn (chạy hàng ngày 00:00)
-- UPDATE wp_wms_product_batches SET status = 'expired'
-- WHERE expiry_date < CURDATE() AND status = 'active' AND is_quarantine = 0;

-- [2] Đánh dấu công nợ quá hạn (chạy hàng ngày 00:00)
-- UPDATE wp_wms_credit_ledger SET is_overdue = 1
-- WHERE due_date < CURDATE() AND amount > 0 AND is_overdue = 0;

-- [3] Tính tổng nợ hiện tại của một đại lý (KHÔNG dùng balance_after)
-- SELECT SUM(amount) as current_debt FROM wp_wms_credit_ledger WHERE agent_id = ?;

-- [4] Tính số tiền quá hạn
-- SELECT SUM(amount) as overdue FROM wp_wms_credit_ledger
-- WHERE agent_id = ? AND due_date < CURDATE() AND is_overdue = 1;

-- [5] FEFO query — lấy lô cần xuất trước (hết hạn sớm nhất, còn hàng, không kiểm dịch)
-- SELECT b.id, b.batch_number, b.expiry_date, i.quantity - i.allocated as available
-- FROM wp_wms_product_batches b
-- JOIN wp_wms_inventory i ON i.batch_id = b.id
-- WHERE b.product_id = ? AND b.status = 'active' AND b.is_quarantine = 0
--   AND (i.quantity - i.allocated) > 0
-- ORDER BY b.expiry_date ASC
-- LIMIT 1;

SET FOREIGN_KEY_CHECKS = 1;

-- ============================================================
-- TỔNG KẾT THAY ĐỔI SO VỚI SCHEMA GỐC
-- ============================================================
-- v2.0 — Sửa lỗi:
--   FIX-1: wp_wms_inventory — thêm allocated DECIMAL(10,2) + virtual column available
--   FIX-2: Tất cả cột quantity — đổi INT → DECIMAL(10,2)
--   FIX-3: wp_wms_virtual_inventory — sửa UNIQUE KEY (thêm order_id vào key)
--   FIX-4: wp_wms_credit_ledger — xóa balance_after, thêm is_overdue, đổi ENUM
-- Cải thiện:
--   + wp_wms_agents: thêm blocked_at, blocked_by, email UNIQUE, ENUM status
--   + wp_wms_product_batches: thêm location, is_quarantine, status, FEFO index
--   + wp_wms_order_metadata: thêm order_code, export_type, ENUM status
--   + wp_wms_inventory_log: thêm quantity_before, thêm allocation/deallocation types
--   + wp_wms_settings: thêm setting_type, bổ sung 5 keys mặc định
-- Bổ sung mới:
--   + wp_wms_consignment_settlements (chốt sổ ký gửi)
--   + wp_wms_audit_logs (nhật ký kiểm toán toàn hệ thống)
--   + wp_wms_notifications (thông báo nội bộ)
--   + wp_wms_wc_sync_log (log đồng bộ WooCommerce)
-- ============================================================
```