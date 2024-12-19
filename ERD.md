# ERD
![image](https://github.com/user-attachments/assets/58b97042-3149-4acf-94a8-09849becf524)
https://www.erdcloud.com/d/q7He9ZKt4se3buCKD

## 엔티티간의 연관관계
### Users ↔ Cart
- 연결 관계: 1:1
- 설명: 한 사용자는 하나의 장바구니(cart)를 가질 수 있습니다.
- users.id → cart.user_id (외래 키)
- 장바구니 상태(Active, Ordered)를 통해 사용자의 현재 활성화된 장바구니와 과거 주문으로 전환된 장바구니를 구분
### Cart ↔ CartItems
- 연결 관계: 1:N
- 설명: 하나의 장바구니는 여러 개의 상품(cart_item)을 담을 수 있습니다.
- cart.id → cart_item.cart_id (외래 키)
- 각 cart_item은 특정 상품(product)과 수량을 저장하며, 동일한 장바구니에서 동일 상품은 중복될 수 없습니다 (UNIQUE(cart_id, product_id)).
### CartItems ↔ Products
- 연결 관계: N:1
- 설명: 장바구니 항목(cart_item)은 하나의 상품(product)을 참조합니다.
- cart_item.product_id → products.id (외래 키)
- 여러 장바구니에서 동일한 상품을 담을 수 있습니다.
### Cart ↔ Orders
- 연결 관계: 1:1
- 설명: 하나의 장바구니(cart)는 주문(order)으로 전환될 수 있습니다.
- cart.id → orders.cart_id (외래 키)
- 주문이 생성되면 장바구니 상태는 Ordered로 변경되고, 주문 내역은 새로운 데이터로 관리됩니다.
### Orders ↔ OrderItems
- 연결 관계: 1:N
- 설명: 하나의 주문(order)은 여러 개의 주문 항목(order_item)을 포함할 수 있습니다.
- orders.id → order_items.order_id (외래 키)
- 각 주문 항목은 특정 상품, 주문 당시의 가격(price_at_order), 그리고 수량을 저장합니다.
### OrderItems ↔ Products
- 연결 관계: N:1
- 설명: 각 주문 항목은 특정 상품(product)과 연결됩니다.
- order_items.product_id → products.id (외래 키)
- 주문 내역에 기록된 상품과 수량은 이후 분석 및 재고 관리에 사용됩니다.