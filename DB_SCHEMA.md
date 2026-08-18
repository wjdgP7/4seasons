# 4Seasons 상품 DB 구조 v1

## products
- id: UUID
- name: 상품명
- category: 수산물/농산물
- origin: 산지
- supplier_id: 공급자
- description: 상세설명
- status: draft/pending/active/sold_out/hidden
- image_url: 대표 이미지
- created_at / updated_at

## product_options
- id
- product_id
- label: 10미/500g 등
- price
- stock_qty

## suppliers
- id
- name
- contact_name
- phone
- region
- status

## orders
- id
- order_no
- buyer_name
- buyer_phone
- shipping_address
- total_price
- payment_status
- order_status
- pg_transaction_id
- created_at

## order_items
- order_id
- product_id
- option_id
- product_name_snapshot
- option_label_snapshot
- unit_price_snapshot
- qty

가격/상품명이 변경되어도 과거 주문이 깨지지 않도록 주문 시점의 상품명/가격을 snapshot으로 저장한다.
