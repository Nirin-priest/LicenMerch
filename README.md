# LicenMerch – Licensed Merchandise E-Commerce Platform

ระบบร้านค้าออนไลน์จำหน่ายสินค้าลิขสิทธิ์แท้

---

# สารบัญ

## Planning
- [1. ข้อมูลกลุ่ม (Group Information)](#1-ข้อมูลกลุ่ม-group-information)
- [2. หลักการและเหตุผล (Rationale)](#2-หลักการและเหตุผล-rationale)
- [3. วัตถุประสงค์ของโครงการ (Objectives)](#3-วัตถุประสงค์ของโครงการ-objectives)
- [4. ผลลัพธ์ที่คาดว่าจะได้รับ (Expected Outcomes)](#4-ผลลัพธ์ที่คาดว่าจะได้รับ-expected-outcomes)
- [5. แนวทางการพัฒนาระบบ (SDLC)](#5-แนวทางการพัฒนาระบบ-sdlc)
- [6. เครื่องมือและเทคโนโลยีที่ใช้ (Tools & Technologies)](#6-เครื่องมือและเทคโนโลยีที่ใช้-tools--technologies)
- [7. แผนการดำเนินงาน 4 สัปดาห์ (Work Plan)](#7-แผนการดำเนินงาน-4-สัปดาห์-work-plan)

## Analysis
- [8. ขอบเขตของระบบ (System Scope)](#8-ขอบเขตของระบบ-system-scope)
- [9. Persona Design – LicenMerch](#9-persona-design--licenmerch)
- [10. Use Case Diagram](#10-use-case-diagram)

## Design
- [11. System Architecture](#11-system-architecture)
- [12. Wireframe / Prototype](#12-wireframe--prototype)
- [13. Class Diagram](#13-class-diagram)
- [14. Sequence Diagram](#14-sequence-diagram)
- [15. Data Schema (JSON)](#15-data-schema-json)

## Testing
- [16. แนวทางการทดสอบระบบ (Testing Approach)](#16-แนวทางการทดสอบระบบ-testing-approach)
- [17. Test Case – LicenMerch](#17-test-case--licenmerch)

---

# Planning

## 1. ข้อมูลกลุ่ม (Group Information)

- ชื่อกลุ่ม: LicenMerch
- จำนวนสมาชิก: 5 คน
- รายชื่อสมาชิก:

| รหัสนักศึกษา | ชื่อและนามสกุล                | หน้าที่                          |
|---------------|--------------------------------|-----------------------------------|
| 67160165      | นายธนกร หีบเงิน                | ผู้พัฒนา Frontend/Backend         |
| 67160449      | นายณฐมน โชติกุล                | ผู้พัฒนา Frontend/Backend         |
| 67132694      | นายนิรินทร์ เทพวิสุทธิพันธ์ุ   | ผู้พัฒนา Frontend/Backend         |
| 67167855      | นายกฤตณัฐ อิ้วสมจิตร           | ผู้ออกแบบฐานข้อมูลและระบบสิทธิ์   |
| 67185699      | นางสาว กนกกร ทะทอง             | ผู้จัดทำเอกสารและทดสอบระบบ       |

---

## 2. หลักการและเหตุผล (Rationale)

ในปัจจุบันตลาดสินค้าลิขสิทธิ์แท้ (Licensed Merchandise) มีความต้องการสูง แต่ผู้บริโภคยังประสบปัญหาสินค้าลอกเลียนแบบและการซื้อขายที่ไม่โปร่งใส

การพัฒนาระบบร้านค้าออนไลน์ที่เน้นการจำหน่ายสินค้าลิขสิทธิ์แท้ จะช่วยสร้างความเชื่อมั่นให้กับลูกค้า เพิ่มความสะดวกในการเลือกซื้อ และสนับสนุนการป้องกันการละเมิดลิขสิทธิ์

โครงการนี้จึงมีเป้าหมายเพื่อสร้างแพลตฟอร์มที่ทันสมัย ปลอดภัย และตอบโจทย์ทั้งลูกค้าและผู้ดูแลระบบ

---

## 3. วัตถุประสงค์ของโครงการ (Objectives)

1. พัฒนาระบบร้านค้าออนไลน์สำหรับสินค้าลิขสิทธิ์แท้ ที่ลูกค้าสามารถเข้าถึงสินค้าได้สะดวกและมั่นใจในความถูกต้อง
2. รองรับการสั่งซื้อสินค้าและการสั่งซื้อล่วงหน้า (Pre‑Order) เพื่อเพิ่มทางเลือกให้ลูกค้า
3. สร้างระบบรีวิวสินค้า และแสดงป้ายยืนยันสินค้าลิขสิทธิ์แท้ (Authentic Badge) ซึ่งพนักงานเป็นผู้ตรวจสอบและยืนยันสถานะขณะเพิ่ม/แก้ไขข้อมูลสินค้าเข้าระบบ เพื่อสร้างความน่าเชื่อถือและช่วยลูกค้าตัดสินใจ
4. จัดทำระบบจัดการสินค้าคงคลังและรายงาน Dashboard เพื่อช่วยผู้ดูแลระบบในการบริหารจัดการและติดตามยอดขาย

---

## 4. ผลลัพธ์ที่คาดว่าจะได้รับ (Expected Outcomes)

1. ลูกค้าสามารถเข้าถึงและซื้อสินค้าลิขสิทธิ์แท้ได้สะดวก มั่นใจในความถูกต้อง และมีระบบรีวิวเพื่อช่วยตัดสินใจ
2. ระบบรองรับการสั่งซื้อสินค้าและการสั่งซื้อล่วงหน้า (Pre‑Order) ได้อย่างมีประสิทธิภาพ
3. ผู้ดูแลระบบสามารถจัดการข้อมูลสินค้า คำสั่งซื้อ และสินค้าคงคลังได้ง่าย พร้อม Dashboard สำหรับติดตามยอดขายและสินค้าขายดี
4. ระบบมีความปลอดภัย โปร่งใส และสามารถตรวจสอบการใช้งานได้อย่างต่อเนื่อง
5. ระบบสามารถปรับปรุงและขยายฟีเจอร์เพิ่มเติมได้ในอนาคต เพื่อรองรับจำนวนผู้ใช้งานที่เพิ่มขึ้น

---

## 5. แนวทางการพัฒนาระบบ (SDLC)

### Planning

กำหนดขอบเขตโครงการ, วัตถุประสงค์, และการแบ่งหน้าที่ของสมาชิกในทีม รวมถึงการเลือกเทคโนโลยีหลัก (Next.js, PostgreSQL) และเครื่องมือที่ใช้ (Figma, Draw.io, Git, GitHub)

### Analysis

วิเคราะห์ความต้องการของผู้ใช้งาน (Customer, Staff, Admin) และปัญหาที่พบในตลาดสินค้าลิขสิทธิ์ เช่น สินค้าปลอม, การจัดการสต็อก, ความโปร่งใสในการซื้อขาย

จัดทำ User Requirement และ Use Case Diagram เพื่อแสดงความสัมพันธ์ระหว่างผู้ใช้งานกับระบบ

### Design

ออกแบบสถาปัตยกรรมระบบ (System Architecture), ฐานข้อมูล (Data Schema), API Design และ UI/UX ผ่าน Wireframe/Prototype

จัดทำ Class Diagram และ Sequence Diagram เพื่อกำหนดโครงสร้างและลำดับการทำงานของระบบ

### Development

พัฒนาระบบด้วย Next.js (React + Node.js) เชื่อมต่อกับฐานข้อมูล PostgreSQL

สร้างฟังก์ชันหลัก เช่น การจัดการสมาชิก, การจัดการสินค้า, ระบบตะกร้า, การสั่งซื้อ, การชำระเงิน (Mockup), และ Dashboard

### Testing

ทดสอบระบบด้วย User Acceptance Testing (UAT) โดยใช้ Manual Testing

ตรวจสอบการทำงานของฟังก์ชันหลัก, ความถูกต้องของข้อมูล, และประสบการณ์ผู้ใช้งาน

### Deployment

นำระบบขึ้นใช้งานโดยใช้บริการ Cloud/Hosting ที่รองรับ Next.js และฐานข้อมูล PostgreSQL

- **Frontend/Backend**: Deploy ผ่าน Vercel
- **Database**: ใช้บริการ Cloud Database เช่น Supabase (PostgreSQL)
- **Version Control & CI/CD**: ใช้ GitHub ร่วมกับ GitHub Actions เพื่อทำ Continuous Deployment อัตโนมัติ
- **Environment Variables**: จัดการค่าเชื่อมต่อฐานข้อมูลและ API Key ผ่านระบบ Environment ของแพลตฟอร์ม
- **Documentation**: จัดทำคู่มือการใช้งานและการดูแลระบบ พร้อมสาธิตการทำงานตอนนำเสนอ

### Maintenance

วางแผนการปรับปรุงและแก้ไขระบบอย่างต่อเนื่อง เช่น

- การอัปเดตฟีเจอร์ใหม่ตามความต้องการของผู้ใช้งาน
- การแก้ไขบั๊กและปัญหาที่พบจากการใช้งานจริง
- การตรวจสอบและอัปเดต Security Patch เพื่อความปลอดภัยของข้อมูล
- การสำรองข้อมูล (Backup) และการกู้คืนข้อมูล (Recovery)
- การตรวจสอบ Log การใช้งานและประสิทธิภาพของระบบ
- การปรับปรุงประสิทธิภาพเพื่อรองรับจำนวนผู้ใช้งานที่เพิ่มขึ้น

---

## 6. เครื่องมือและเทคโนโลยีที่ใช้ (Tools & Technologies)

| หมวดหมู่ | เทคโนโลยี | หมายเหตุ |
|---|---|---|
| Frontend | Next.js (React + Node.js) | UI ทั้ง 3 ฝั่ง: Customer / Staff / Admin |
| Backend | Next.js API Routes | รวม Middleware ตรวจสอบ Auth (JWT) ก่อนเข้าถึง API |
| Database | PostgreSQL (ผ่าน Supabase) | เปิดใช้งาน Row Level Security (RLS) และ Connection Pooler (Supavisor) |
| Authentication | Supabase Auth | จัดการ Login/Register และแยกสิทธิ์ Customer/Staff/Admin |
| Payment | Mockup Payment (จำลองการชำระเงิน) | ไม่เชื่อมต่อ Payment Gateway จริง เนื่องจากอยู่นอกขอบเขตเวลาโครงการ 4 สัปดาห์ |
| Design Tools | Figma, Draw.io | ออกแบบ UI/UX และ Diagram ต่างๆ |
| Version Control | Git, GitHub | พร้อม GitHub Actions สำหรับ CI/CD |
| Deployment | Vercel (Frontend/Backend), Supabase (Database) | Continuous Deployment อัตโนมัติจาก GitHub |
| Collaboration | Discord | สื่อสารและติดตามงานภายในทีม |

---

## 7. แผนการดำเนินงาน 4 สัปดาห์ (Work Plan)

- **สัปดาห์ที่ 1**: Planning & Requirement Gathering
  (Project Charter, Rationale, Objectives, User Requirements)

- **สัปดาห์ที่ 2**: System Design
  (Use Case Diagram, Class Diagram, Sequence Diagram, System Architecture, Wireframe/Prototype, Database Schema)

- **สัปดาห์ที่ 3**: Development
  (Frontend UI/UX, Backend API & Database Integration, Core Features Implementation)

- **สัปดาห์ที่ 4**: Testing, Deployment & Presentation
  (UAT – Manual Testing, Bug Fix, Deploy to Vercel + Supabase, Prepare Documentation & Demo Presentation)

---

# Analysis

## 8. ขอบเขตของระบบ (System Scope)

### 8.1 ลูกค้า (Customer)

- สมัครสมาชิก
- เข้าสู่ระบบ
- เพิ่มสินค้าในตะกร้า
- เพิ่มคำสั่งซื้อ
- สั่งซื้อล่วงหน้า
- ค้นหาสินค้า
- ดูรายละเอียดสินค้า
- ติดตามสถานะคำสั่งซื้อ
- รีวิวสินค้า

### 8.2 พนักงาน (Staff)

- จัดการข้อมูลสินค้า
- ตรวจสอบคำสั่งซื้อ
- ตรวจสอบสถานะการชำระเงิน
- จัดการสินค้าคงคลัง
- แจ้งเตือนสินค้าคงเหลือใกล้หมด

### 8.3 ผู้ดูแลระบบ (Admin)

- จัดการสิทธิ์การเข้าถึงของผู้ใช้งาน
- ดูแลความปลอดภัยของข้อมูลและระบบ
- ตรวจสอบการใช้งานระบบโดยรวม (จำนวนผู้เข้าใช้งาน, การทำงานของฟังก์ชันหลัก)
- เข้าถึง **Dashboard** ที่สรุปข้อมูลสำคัญ (ยอดขายรายวัน/รายเดือน, สินค้าขายดี, และจำนวนผู้ใช้งาน)

---

## 9. Persona Design – LicenMerch

### 9.1 Customer (ลูกค้า)

- **Profile**: ผู้ใช้ทั่วไปที่ต้องการซื้อสินค้าลิขสิทธิ์แท้
- **Goals**:
  - ซื้อสินค้าแท้ได้สะดวกและมั่นใจ
  - มีตัวเลือก Pre‑Order สำหรับสินค้าพิเศษ
  - อ่านรีวิวก่อนตัดสินใจ
- **Pain Points**:
  - กลัวสินค้าปลอม
  - ระบบสั่งซื้อไม่โปร่งใส
  - การติดตามสถานะคำสั่งซื้อไม่ชัดเจน
- **Behaviors**:
  - ค้นหาสินค้าผ่านระบบ Search
  - เพิ่มสินค้าในตะกร้าและสั่งซื้อ
  - รีวิวสินค้าเพื่อแชร์ประสบการณ์

### 9.2 Staff (พนักงาน)

- **Profile**: ผู้ดูแลข้อมูลสินค้าและคำสั่งซื้อ
- **Goals**:
  - จัดการข้อมูลสินค้าได้ง่าย
  - ตรวจสอบคำสั่งซื้อและการชำระเงินได้รวดเร็ว
  - จัดการสต็อกและแจ้งเตือนสินค้าคงเหลือ
- **Pain Points**:
  - การจัดการสต็อกไม่เป็นระบบ
  - การตรวจสอบการชำระเงินล่าช้า
- **Behaviors**:
  - อัปเดตข้อมูลสินค้า
  - ตรวจสอบคำสั่งซื้อและสถานะการชำระเงิน
  - จัดการสินค้าคงคลังและแจ้งเตือน Stock Alert

### 9.3 Admin (ผู้ดูแลระบบ)

- **Profile**: ผู้บริหารจัดการระบบและความปลอดภัย
- **Goals**:
  - จัดการสิทธิ์ผู้ใช้งาน
  - ดูแลความปลอดภัยของข้อมูลและระบบ
  - ตรวจสอบการใช้งานระบบโดยรวม
  - เข้าถึง Dashboard เพื่อดูยอดขายและผู้ใช้งาน
- **Pain Points**:
  - ความเสี่ยงด้านความปลอดภัยของข้อมูล
  - การตรวจสอบระบบไม่ครอบคลุม
- **Behaviors**:
  - กำหนดสิทธิ์การเข้าถึง
  - ตรวจสอบ System Logs
  - วิเคราะห์ข้อมูลผ่าน Dashboard

---

## 10. Use Case Diagram

```mermaid
flowchart LR
    %% ===== Actors =====
    Customer([👤 Customer])
    Staff([👤 Staff])
    Admin([👤 Admin])

    %% ===== Customer Use Cases =====
    subgraph UC_Customer["Use Case: Customer"]
        UC1((Register))
        UC2((Login))
        UC3((Search Product))
        UC4((View Product Detail))
        UC5((Add to Cart))
        UC6((Place Order))
        UC6b((Pre-Order))
        UC7((Track Order Status))
        UC8((Review Product))
    end

    %% ===== Staff Use Cases =====
    subgraph UC_Staff["Use Case: Staff"]
        UC9((Manage Product))
        UC10((Check Orders))
        UC11((Verify Payment))
        UC12((Manage Inventory))
        UC13((Low Stock Alert))
    end

    %% ===== Admin Use Cases =====
    subgraph UC_Admin["Use Case: Admin"]
        UC14((Manage User Roles))
        UC15((Manage System Security))
        UC16((Monitor System Logs))
        UC17((View Dashboard / Sales Report))
    end

    %% ===== Actor - Use Case Association =====
    Customer --- UC1
    Customer --- UC2
    Customer --- UC3
    Customer --- UC4
    Customer --- UC5
    Customer --- UC6
    Customer --- UC7
    Customer --- UC8

    Staff --- UC9
    Staff --- UC10
    Staff --- UC11
    Staff --- UC12
    Staff --- UC13

    Admin --- UC14
    Admin --- UC15
    Admin --- UC16
    Admin --- UC17

    %% ===== INCLUDE Relationships : Base -> Included =====
    UC5 -.->|"include"| UC2
    UC6 -.->|"include"| UC2
    UC6 -.->|"include"| UC5
    UC7 -.->|"include"| UC2
    UC8 -.->|"include"| UC2
    UC11 -.->|"include"| UC10

    %% ===== EXTEND Relationships : Extension -> Base =====
    UC6b -.->|"extend"| UC6
    UC13 -.->|"extend"| UC12
```

### Legend / สรุปเส้นทั้งหมด

| Type            | Relationship                       | Meaning                                                          |
|------------------|-------------------------------------|--------------------------------------------------------------------|
| `<<include>>`    | Add to Cart → Login                 | ต้อง login ก่อนถึงจะเพิ่มตะกร้าได้ (บังคับเสมอ)                    |
| `<<include>>`    | Place Order → Login                 | ต้อง login ก่อนสั่งซื้อ                                            |
| `<<include>>`    | Place Order → Add to Cart           | สั่งซื้อต้องผ่านตะกร้าเสมอ                                         |
| `<<include>>`    | Track Order Status → Login          | ต้อง login ก่อนดูสถานะคำสั่งซื้อ                                   |
| `<<include>>`    | Review Product → Login              | ต้อง login ก่อนรีวิวสินค้า                                        |
| `<<include>>`    | Verify Payment → Check Orders       | ต้องเปิดดูคำสั่งซื้อก่อนถึงตรวจสอบการชำระเงินได้                  |
| `<<extend>>`     | Pre-Order → Place Order             | Pre-Order เป็น flow เสริม เกิดขึ้นเฉพาะกรณีมีเงื่อนไข             |
| `<<extend>>`     | Low Stock Alert → Manage Inventory  | แจ้งเตือนเป็น flow เสริม เกิดขึ้นเมื่อสต็อกต่ำกว่าเกณฑ์            |

---

# Design

## 11. System Architecture

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        direction LR
        CUI["Customer UI<br/>(Next.js Frontend)"]
        SUI["Staff UI<br/>(Next.js Frontend)"]
        AUI["Admin UI<br/>(Next.js Frontend)"]
    end

    MW["Middleware<br/>(Auth Check)"]

    subgraph API["Application Layer — Next.js API Routes"]
        direction LR
        AuthS["Auth Service<br/>(Supabase Auth)"]
        ProdS["Product Service"]
        CartS["Cart Service"]
        OrderS["Order Service"]
        InvS["Inventory Service"]
        PayS["Payment Service<br/>(Mockup)"]
        NotiS["Notification Service"]
        SecS["Security Service"]
        LogS["System Log Service"]
        RepS["Report Service"]
    end

    DB[("PostgreSQL Database<br/>(Supabase + RLS)")]

    Client --> MW
    MW --> API
    API --> DB

    subgraph Deploy["Deployment & DevOps"]
        direction LR
        Vercel["Vercel<br/>(Frontend/Backend Hosting)"]
        GitHub["GitHub + GitHub Actions<br/>(Version Control & CI/CD)"]
    end
    GitHub -.->|"Continuous Deployment"| Vercel
    Vercel -.->|"hosts"| Client
    Vercel -.->|"hosts"| API
    Vercel -.->|"connects to"| DB
```

---

## 12. Wireframe / Prototype

- [Figma: Merchandise Website](https://www.figma.com/design/KWfTF4sHHFVI3LvBiKrWnX/Merchandise-Website?node-id=1-279&t=dbWMCWvkqqb6p134-1)

---

## 13. Class Diagram

```mermaid
classDiagram
    direction LR

    %% ================= ENUM =================
    class UserRole {
        <<enumeration>>
        CUSTOMER
        STAFF
        ADMIN
    }

    class OrderStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        SHIPPED
        DELIVERED
        CANCELLED
    }

    class PaymentStatus {
        <<enumeration>>
        PENDING
        PAID
        FAILED
        REFUNDED
    }

    %% ================= USER HIERARCHY =================
    class User {
        <<abstract>>
        -id: string
        -email: string
        -passwordHash: string
        -fullName: string
        -phone: string
        -address: string
        -role: UserRole
        -createdAt: Date
        -updatedAt: Date
        +register() void
        +login(email, password) boolean
        +logout() void
        +updateProfile(data) void
    }

    class Customer {
        +addToCart(productId, qty) void
        +placeOrder(cartId) Order
        +placePreOrder(productId, qty) PreOrder
        +trackOrder(orderId) OrderStatus
        +writeReview(productId, rating, comment) Review
    }

    class Staff {
        +manageProduct(product) void
        +checkOrder(orderId) Order
        +verifyPayment(paymentId) boolean
        +manageInventory(productId, qty) void
        +sendStockAlert(productId) StockAlert
    }

    class Admin {
        +manageUserRole(userId, role) void
        +viewSystemLog() SystemLog[]
        +viewDashboard() Dashboard
        +manageSecuritySettings() void
    }

    %% ================= CATALOG =================
    class Product {
        -id: string
        -name: string
        -description: string
        -price: number
        -sku: string
        -category: string
        -stockQuantity: number
        -imageUrl: string
        -isAuthentic: boolean
        -isPreOrderAvailable: boolean
        -releaseDate: Date
        -status: string
        +checkAvailability() boolean
        +updateStock(qty) void
        +getProductDetail() Product
        +searchProduct(keyword, category)$ Product[]
    }

    %% ================= CART =================
    class Cart {
        -id: string
        -customerId: string
        -createdAt: Date
        +addItem(productId, qty) void
        +removeItem(productId) void
        +getTotal() number
        +getCartItems() CartItem[]
    }

    class CartItem {
        -id: string
        -cartId: string
        -productId: string
        -quantity: number
        -unitPrice: number
        +getSubtotal() number
    }

    %% ================= ORDER =================
    class Order {
        -id: string
        -customerId: string
        -orderDate: Date
        -status: OrderStatus
        -totalAmount: number
        -shippingAddress: string
        +calculateTotal() number
        +updateStatus(status) void
        +cancelOrder() void
    }

    class OrderItem {
        -id: string
        -orderId: string
        -productId: string
        -quantity: number
        -unitPrice: number
        +getSubtotal() number
    }

    class PreOrder {
        -expectedReleaseDate: Date
        +confirmPreOrder() void
    }

    class Payment {
        -id: string
        -orderId: string
        -amount: number
        -method: string
        -status: PaymentStatus
        -paidAt: Date
        +verifyPayment() boolean
        +processRefund() void
    }

    %% ================= REVIEW =================
    class Review {
        -id: string
        -customerId: string
        -productId: string
        -rating: number
        -comment: string
        -createdAt: Date
        +submitReview() void
        +editReview(comment) void
    }

    %% ================= INVENTORY =================
    class Inventory {
        -id: string
        -productId: string
        -stockQuantity: number
        -reorderThreshold: number
        -lastUpdated: Date
        +checkStockLevel() boolean
        +updateStock(qty) void
        +triggerLowStockAlert() StockAlert
    }

    class StockAlert {
        -id: string
        -productId: string
        -alertDate: Date
        -message: string
        -isResolved: boolean
        +resolveAlert() void
    }

    %% ================= ADMIN / SYSTEM =================
    class SystemLog {
        -id: string
        -userId: string
        -action: string
        -timestamp: Date
        -ipAddress: string
    }

    class SecuritySettings {
        -id: string
        -settingKey: string
        -settingValue: string
        -updatedBy: string
        -updatedAt: Date
        +updateSetting(key, value) void
    }

    class Notification {
        -id: string
        -recipientId: string
        -type: string
        -message: string
        -isRead: boolean
        -sentAt: Date
        +markAsRead() void
    }

    class Dashboard {
        +getDailySales() number
        +getMonthlySales() number
        +getTopSellingProducts() Product[]
        +getUserStatistics() object
    }

    %% ================= RELATIONSHIPS =================
    User <|-- Customer : inherits
    User <|-- Staff : inherits
    User <|-- Admin : inherits
    User "1" --> "1" UserRole : has

    Order "1" --> "1" OrderStatus : has
    Payment "1" --> "1" PaymentStatus : has

    Customer "1" *-- "0..1" Cart : owns
    Cart "1" *-- "*" CartItem : contains
    CartItem "*" --> "1" Product : references

    Customer "1" --> "*" Order : places
    Order "1" *-- "*" OrderItem : contains
    OrderItem "*" --> "1" Product : references
    Order "1" *-- "1" Payment : requires
    Order <|-- PreOrder : inherits

    Customer "1" --> "*" Review : writes
    Review "*" --> "1" Product : reviews

    Staff "1" --> "*" Product : manages
    Staff "1" --> "*" Order : checks
    Staff "1" --> "1" Inventory : manages
    Product "1" -- "1" Inventory : tracked by
    Inventory "1" ..> "*" StockAlert : triggers

    Admin "1" --> "*" User : manages
    Admin "1" --> "*" SystemLog : monitors
    Admin "1" --> "*" SecuritySettings : configures
    Admin "1" ..> Dashboard : views
    Dashboard ..> Order : aggregates
    Dashboard ..> Product : aggregates

    User "1" --> "*" Notification : receives
    Order "1" ..> "*" Notification : triggers
    Inventory "1" ..> "*" Notification : triggers
```

---

## 14. Sequence Diagram

### 14.1 Customer : สมัครสมาชิก, เข้าสู่ระบบ, ค้นหา/สั่งซื้อสินค้า, ติดตามสถานะ, รีวิว

```mermaid
sequenceDiagram
    actor Customer as ลูกค้า (Customer)
    participant UI as Customer UI (Frontend)
    participant Auth as Auth Service
    participant Prod as Product Service
    participant Cart as Cart Service
    participant Order as Order Service
    participant Inv as Inventory Service
    participant Pay as Payment Service
    participant Noti as Notification Service
    participant DB as Database

    %% ===== 1. Register =====
    Customer->>UI: 1. กรอกข้อมูลสมัครสมาชิก
    activate UI
    UI->>Auth: 1.1 register(fullName, email, password)
    activate Auth
    Auth->>DB: 1.1.1 INSERT User (role=CUSTOMER)
    activate DB
    DB-->>Auth: 1.1.2 บันทึกสำเร็จ
    deactivate DB
    Auth-->>UI: 1.2 สมัครสมาชิกสำเร็จ
    deactivate Auth
    UI-->>Customer: 1.3 แสดงผลสำเร็จ / ไปหน้า Login
    deactivate UI

    %% ===== 2. Login =====
    Customer->>UI: 2. กรอก Email/Password (Login)
    activate UI
    UI->>Auth: 2.1 login(email, password)
    activate Auth
    Auth->>DB: 2.1.1 ตรวจสอบข้อมูลผู้ใช้
    activate DB
    DB-->>Auth: 2.1.2 ข้อมูลผู้ใช้ + role
    deactivate DB
    Auth-->>UI: 2.2 เข้าสู่ระบบสำเร็จ (token)
    deactivate Auth
    UI-->>Customer: 2.3 แสดงหน้าหลัก (Homepage)
    deactivate UI

    %% ===== 3. Search Product =====
    Customer->>UI: 3. ค้นหาสินค้า (Search)
    activate UI
    UI->>Prod: 3.1 searchProduct(keyword, category)
    activate Prod
    Prod->>DB: 3.1.1 query Product
    activate DB
    DB-->>Prod: 3.1.2 รายการสินค้า
    deactivate DB
    Prod-->>UI: 3.2 แสดงรายการสินค้า
    deactivate Prod
    UI-->>Customer: 3.3 ผลการค้นหา
    deactivate UI

    %% ===== 4. View Product Detail =====
    Customer->>UI: 4. เลือกดูรายละเอียดสินค้า
    activate UI
    UI->>Prod: 4.1 getProductDetail(productId)
    activate Prod
    Prod->>DB: 4.1.1 SELECT Product + Review
    activate DB
    DB-->>Prod: 4.1.2 ข้อมูลสินค้า/รีวิว
    deactivate DB
    Prod-->>UI: 4.2 แสดงรายละเอียดสินค้า
    deactivate Prod
    UI-->>Customer: 4.3 หน้ารายละเอียดสินค้า
    deactivate UI

    %% ===== 5. Add to Cart (include Login) =====
    Customer->>UI: 5. เพิ่มสินค้าลงตะกร้า
    activate UI
    UI->>Cart: 5.1 addToCart(customerId, productId, qty)
    activate Cart
    Cart->>Inv: 5.1.1 checkAvailability(productId, qty)
    activate Inv
    Inv-->>Cart: 5.1.2 สต็อกเพียงพอ
    deactivate Inv
    Cart->>DB: 5.1.3 INSERT/UPDATE CartItem
    activate DB
    DB-->>Cart: 5.1.4 บันทึกสำเร็จ
    deactivate DB
    Cart-->>UI: 5.2 อัปเดตจำนวนสินค้าในตะกร้า
    deactivate Cart
    UI-->>Customer: 5.3 แสดงตะกร้าล่าสุด
    deactivate UI

    %% ===== 6. Place Order (include Login, Add to Cart | extend Pre-Order) =====
    Customer->>UI: 6. ยืนยันสั่งซื้อ (Checkout)
    activate UI
    UI->>Order: 6.1 placeOrder(customerId, cartId, address)
    activate Order
    Order->>Cart: 6.1.1 getCartItems(cartId)
    activate Cart
    Cart-->>Order: 6.1.2 รายการสินค้าในตะกร้า
    deactivate Cart
    Order->>Inv: 6.1.3 ตรวจสอบและจองสต็อกสินค้า
    activate Inv
    Inv-->>Order: 6.1.4 จองสต็อกสำเร็จ
    deactivate Inv

    opt 6.1.5 <<extend>> กรณีสั่งซื้อล่วงหน้า (Pre-Order)
        Order->>Order: 6.1.5.1 สร้าง PreOrder (expectedReleaseDate)
    end

    Order->>DB: 6.1.6 INSERT Order + OrderItem (PENDING)
    activate DB
    DB-->>Order: 6.1.7 บันทึกสำเร็จ
    deactivate DB
    Order->>Pay: 6.1.8 createPayment(orderId, amount)
    activate Pay
    Pay->>DB: 6.1.8.1 INSERT Payment (PENDING)
    activate DB
    DB-->>Pay: 6.1.8.2 บันทึกสำเร็จ
    deactivate DB
    Pay-->>Order: 6.1.9 ข้อมูลการชำระเงิน (Mockup)
    deactivate Pay
    Order->>Noti: 6.1.10 ส่งแจ้งเตือนคำสั่งซื้อใหม่
    activate Noti
    Noti-->>Order: 6.1.11 ส่งอีเมล/แจ้งเตือนสำเร็จ
    deactivate Noti
    Order-->>UI: 6.2 สั่งซื้อสำเร็จ
    deactivate Order
    UI-->>Customer: 6.3 แสดงผลสั่งซื้อสำเร็จ + เลขคำสั่งซื้อ
    deactivate UI

    %% ===== 7. Track Order Status (include Login) =====
    Customer->>UI: 7. ตรวจสอบสถานะคำสั่งซื้อ
    activate UI
    UI->>Order: 7.1 trackOrder(orderId)
    activate Order
    Order->>DB: 7.1.1 SELECT สถานะคำสั่งซื้อ
    activate DB
    DB-->>Order: 7.1.2 สถานะปัจจุบัน
    deactivate DB
    Order-->>UI: 7.2 แสดงสถานะคำสั่งซื้อ
    deactivate Order
    UI-->>Customer: 7.3 หน้าติดตามคำสั่งซื้อ
    deactivate UI

    %% ===== 8. Review Product (include Login) =====
    Customer->>UI: 8. เขียนรีวิวสินค้า
    activate UI
    UI->>Prod: 8.1 submitReview(customerId, productId, rating, comment)
    activate Prod
    Prod->>DB: 8.1.1 INSERT Review
    activate DB
    DB-->>Prod: 8.1.2 บันทึกสำเร็จ
    deactivate DB
    Prod-->>UI: 8.2 ยืนยันการรีวิว
    deactivate Prod
    UI-->>Customer: 8.3 แสดงรีวิวที่เพิ่ม
    deactivate UI
```

### 14.2 Staff : จัดการสินค้า, ตรวจสอบคำสั่งซื้อ/การชำระเงิน, จัดการสต็อก, แจ้งเตือนสต็อกใกล้หมด

```mermaid
sequenceDiagram
    actor Staff as พนักงาน (Staff)
    participant UI as Staff UI (Frontend)
    participant Prod as Product Service
    participant Order as Order Service
    participant Pay as Payment Service
    participant Inv as Inventory Service
    participant Noti as Notification Service
    participant DB as Database

    %% ===== 1. Manage Product (STF-001) =====
    Staff->>UI: 1. เข้าสู่ระบบและจัดการข้อมูลสินค้า
    activate UI
    UI->>Prod: 1.1 manageProduct(product)
    activate Prod
    Prod->>DB: 1.1.1 INSERT/UPDATE Product
    activate DB
    DB-->>Prod: 1.1.2 บันทึกสำเร็จ
    deactivate DB
    Prod-->>UI: 1.2 อัปเดตข้อมูลสินค้าสำเร็จ
    deactivate Prod
    UI-->>Staff: 1.3 แสดงผลการบันทึก
    deactivate UI

    %% ===== 2. Check Orders (STF-002) =====
    Staff->>UI: 2. ตรวจสอบคำสั่งซื้อใหม่
    activate UI
    UI->>Order: 2.1 checkOrder(orderId)
    activate Order
    Order->>DB: 2.1.1 SELECT Order + OrderItem
    activate DB
    DB-->>Order: 2.1.2 ข้อมูลคำสั่งซื้อ
    deactivate DB
    Order-->>UI: 2.2 แสดงรายการคำสั่งซื้อ
    deactivate Order
    UI-->>Staff: 2.3 หน้ารายการคำสั่งซื้อ
    deactivate UI

    %% ===== 3. Verify Payment (STF-003, include Check Orders) =====
    Staff->>UI: 3. ตรวจสอบสถานะการชำระเงิน
    activate UI
    UI->>Pay: 3.1 verifyPayment(paymentId)
    activate Pay
    Pay->>DB: 3.1.1 SELECT Payment
    activate DB
    DB-->>Pay: 3.1.2 ข้อมูลการชำระเงิน
    deactivate DB
    Pay->>Order: 3.1.3 updateStatus(orderId, CONFIRMED)
    activate Order
    Order->>DB: 3.1.3.1 UPDATE Order.status
    activate DB
    DB-->>Order: 3.1.3.2 บันทึกสำเร็จ
    deactivate DB
    Order-->>Pay: 3.1.4 อัปเดตสถานะสำเร็จ
    deactivate Order
    Pay-->>UI: 3.2 ผลการตรวจสอบการชำระเงิน
    deactivate Pay
    UI-->>Staff: 3.3 แสดงผลการตรวจสอบ
    deactivate UI

    %% ===== 4. Manage Inventory (STF-004) =====
    Staff->>UI: 4. ปรับปรุงสต็อกสินค้า
    activate UI
    UI->>Inv: 4.1 manageInventory(productId, qty)
    activate Inv
    Inv->>DB: 4.1.1 UPDATE Inventory.stockQuantity
    activate DB
    DB-->>Inv: 4.1.2 บันทึกสำเร็จ
    deactivate DB
    Inv-->>UI: 4.2 ยืนยันการอัปเดตสต็อก
    deactivate Inv
    UI-->>Staff: 4.3 แสดงผลสต็อกล่าสุด
    deactivate UI

    %% ===== 5. Stock Alert (STF-005, extend Manage Inventory) =====
    opt 5. <<extend>> สต็อกต่ำกว่าเกณฑ์ที่กำหนด
        Inv->>Inv: 5.1 checkStockLevel() / triggerLowStockAlert()
        activate Inv
        Inv->>DB: 5.1.1 INSERT StockAlert
        activate DB
        DB-->>Inv: 5.1.2 บันทึกสำเร็จ
        deactivate DB
        Inv->>Noti: 5.1.3 sendStockAlert(productId)
        activate Noti
        Noti-->>Staff: 5.1.4 แจ้งเตือนสินค้าคงเหลือใกล้หมด
        deactivate Noti
        deactivate Inv
    end
```

### 14.3 Admin : จัดการสิทธิ์ผู้ใช้งาน, ความปลอดภัยระบบ, ตรวจสอบ Log, Dashboard

```mermaid
sequenceDiagram
    actor Admin as ผู้ดูแลระบบ (Admin)
    participant UI as Admin UI (Dashboard)
    participant Auth as Auth Service
    participant Security as Security Service
    participant Log as System Log Service
    participant Report as Report Service
    participant Order as Order Service
    participant Prod as Product Service
    participant DB as Database

    %% ===== 1. Manage User Roles (ADM-001) =====
    Admin->>UI: 1. เข้าสู่ระบบและจัดการสิทธิ์ผู้ใช้งาน
    activate UI
    UI->>Auth: 1.1 manageUserRole(userId, role)
    activate Auth
    Auth->>DB: 1.1.1 UPDATE User.role
    activate DB
    DB-->>Auth: 1.1.2 บันทึกสำเร็จ
    deactivate DB
    Auth-->>UI: 1.2 อัปเดตสิทธิ์สำเร็จ
    deactivate Auth
    UI-->>Admin: 1.3 แสดงผลการเปลี่ยนสิทธิ์
    deactivate UI

    %% ===== 2. Manage System Security (ADM-002) =====
    Admin->>UI: 2. ตั้งค่าความปลอดภัยของระบบ
    activate UI
    UI->>Security: 2.1 manageSecuritySettings(config)
    activate Security
    Security->>DB: 2.1.1 UPDATE SecuritySettings
    activate DB
    DB-->>Security: 2.1.2 บันทึกสำเร็จ
    deactivate DB
    Security-->>UI: 2.2 บันทึกการตั้งค่าสำเร็จ
    deactivate Security
    UI-->>Admin: 2.3 แสดงผลการตั้งค่า
    deactivate UI

    %% ===== 3. Monitor System Logs (ADM-003) =====
    Admin->>UI: 3. ตรวจสอบการใช้งานระบบ
    activate UI
    UI->>Log: 3.1 viewSystemLog()
    activate Log
    Log->>DB: 3.1.1 SELECT SystemLog
    activate DB
    DB-->>Log: 3.1.2 รายการ Log
    deactivate DB
    Log-->>UI: 3.2 แสดงรายการ Log การใช้งาน
    deactivate Log
    UI-->>Admin: 3.3 หน้ารายงาน System Logs
    deactivate UI

    %% ===== 4. Dashboard / Sales Report (ADM-004) =====
    Admin->>UI: 4. เลือกดู Dashboard
    activate UI
    UI->>Report: 4.1 viewDashboard()
    activate Report
    Report->>Order: 4.1.1 getDailySales() / getMonthlySales()
    activate Order
    Order->>DB: 4.1.1.1 SELECT ยอดขายรายวัน/รายเดือน
    activate DB
    DB-->>Order: 4.1.1.2 ข้อมูลยอดขาย
    deactivate DB
    Order-->>Report: 4.1.2 ข้อมูลยอดขาย
    deactivate Order
    Report->>Prod: 4.1.3 getTopSellingProducts()
    activate Prod
    Prod->>DB: 4.1.3.1 SELECT สินค้าขายดี
    activate DB
    DB-->>Prod: 4.1.3.2 รายการสินค้าขายดี
    deactivate DB
    Prod-->>Report: 4.1.4 รายการสินค้าขายดี
    deactivate Prod
    Report->>DB: 4.1.5 getUserStatistics()
    activate DB
    DB-->>Report: 4.1.6 จำนวนผู้ใช้งาน
    deactivate DB
    Report-->>UI: 4.2 ส่งข้อมูลสรุป Dashboard
    deactivate Report
    UI-->>Admin: 4.3 แสดงผล Dashboard (ยอดขาย/สินค้าขายดี/ผู้ใช้งาน)
    deactivate UI
```

---

## 15. Data Schema (JSON)

> อ้างอิงโครงสร้างตรงจาก Class Diagram (หัวข้อ 13) แปลงเป็น Schema สำหรับ PostgreSQL (Supabase + Row Level Security)
> รูปแบบ: แต่ละ table มี `fields` (ชื่อ, ชนิดข้อมูล, constraint, คำอธิบาย) และ `relations` (FK ที่เชื่อมไปตารางอื่น)

### 15.0 Enum Types

```json
{
  "enums": {
    "user_role": ["CUSTOMER", "STAFF", "ADMIN"],
    "order_status": ["PENDING", "CONFIRMED", "SHIPPED", "DELIVERED", "CANCELLED"],
    "payment_status": ["PENDING", "PAID", "FAILED", "REFUNDED"],
    "product_status": ["ACTIVE", "INACTIVE", "OUT_OF_STOCK", "DISCONTINUED"],
    "notification_type": ["ORDER_UPDATE", "STOCK_ALERT", "PAYMENT_UPDATE", "PROMOTION", "SYSTEM"]
  }
}
```

---

### 15.1 users

รวม Customer / Staff / Admin ไว้ตารางเดียว แยกด้วยคอลัมน์ `role` (แทนการทำ Table Inheritance ตาม Class Diagram)

```json
{
  "table": "users",
  "description": "ผู้ใช้งานระบบทั้งหมด แยกสิทธิ์ด้วย role",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "email": { "type": "varchar(255)", "constraints": ["UNIQUE", "NOT NULL"] },
    "password_hash": { "type": "text", "constraints": ["NOT NULL"] },
    "full_name": { "type": "varchar(255)", "constraints": ["NOT NULL"] },
    "phone": { "type": "varchar(20)", "constraints": ["NULLABLE"] },
    "address": { "type": "text", "constraints": ["NULLABLE"] },
    "role": { "type": "user_role", "constraints": ["NOT NULL", "DEFAULT 'CUSTOMER'"] },
    "created_at": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] },
    "updated_at": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] }
  },
  "relations": {
    "has_many": ["carts (as customer)", "orders (as customer)", "reviews (as customer)",
                 "products (managed_by staff)", "system_logs (as user)",
                 "security_settings (updated_by)", "notifications (as recipient)"]
  }
}
```

---

### 15.2 products

```json
{
  "table": "products",
  "description": "สินค้าลิขสิทธิ์แท้ในระบบ",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "name": { "type": "varchar(255)", "constraints": ["NOT NULL"] },
    "description": { "type": "text", "constraints": ["NULLABLE"] },
    "price": { "type": "numeric(12,2)", "constraints": ["NOT NULL", "CHECK (price >= 0)"] },
    "sku": { "type": "varchar(100)", "constraints": ["UNIQUE", "NOT NULL"] },
    "category": { "type": "varchar(100)", "constraints": ["NOT NULL"] },
    "stock_quantity": { "type": "integer", "constraints": ["NOT NULL", "DEFAULT 0", "CHECK (stock_quantity >= 0)"] },
    "image_url": { "type": "text", "constraints": ["NULLABLE"] },
    "is_authentic": { "type": "boolean", "constraints": ["NOT NULL", "DEFAULT false"], "note": "ยืนยันโดย Staff ขณะเพิ่ม/แก้ไขสินค้า -> แสดง Authentic Badge" },
    "is_preorder_available": { "type": "boolean", "constraints": ["NOT NULL", "DEFAULT false"] },
    "release_date": { "type": "date", "constraints": ["NULLABLE"], "note": "ใช้กับสินค้า Pre-Order" },
    "status": { "type": "product_status", "constraints": ["NOT NULL", "DEFAULT 'ACTIVE'"] },
    "managed_by": { "type": "uuid", "constraints": ["FOREIGN KEY -> users.id", "NOT NULL"] },
    "created_at": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] },
    "updated_at": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] }
  },
  "relations": {
    "has_one": ["inventory"],
    "has_many": ["cart_items", "order_items", "reviews", "stock_alerts"]
  }
}
```

---

### 15.3 carts

```json
{
  "table": "carts",
  "description": "ตะกร้าสินค้าของลูกค้า (1 คนต่อ 1 ตะกร้าที่ active)",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "customer_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> users.id", "NOT NULL"] },
    "created_at": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] }
  },
  "relations": {
    "belongs_to": "users (customer)",
    "has_many": ["cart_items"]
  }
}
```

### 15.4 cart_items

```json
{
  "table": "cart_items",
  "description": "รายการสินค้าภายในตะกร้า",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "cart_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> carts.id", "NOT NULL"] },
    "product_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> products.id", "NOT NULL"] },
    "quantity": { "type": "integer", "constraints": ["NOT NULL", "CHECK (quantity > 0)"] },
    "unit_price": { "type": "numeric(12,2)", "constraints": ["NOT NULL"], "note": "snapshot ราคา ณ ตอนเพิ่มลงตะกร้า" }
  },
  "relations": {
    "belongs_to": ["carts", "products"]
  },
  "computed": { "subtotal": "quantity * unit_price" }
}
```

---

### 15.5 orders

```json
{
  "table": "orders",
  "description": "คำสั่งซื้อ (รวมกรณี Pre-Order ผ่าน flag is_preorder)",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "customer_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> users.id", "NOT NULL"] },
    "order_date": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] },
    "status": { "type": "order_status", "constraints": ["NOT NULL", "DEFAULT 'PENDING'"] },
    "total_amount": { "type": "numeric(12,2)", "constraints": ["NOT NULL"] },
    "shipping_address": { "type": "text", "constraints": ["NOT NULL"] },
    "is_preorder": { "type": "boolean", "constraints": ["NOT NULL", "DEFAULT false"], "note": "<<extend>> ตาม Use Case Pre-Order" },
    "expected_release_date": { "type": "date", "constraints": ["NULLABLE"], "note": "ใช้เมื่อ is_preorder = true (เทียบเท่า PreOrder subclass ใน Class Diagram)" }
  },
  "relations": {
    "belongs_to": "users (customer)",
    "has_many": ["order_items"],
    "has_one": ["payment"]
  }
}
```

### 15.6 order_items

```json
{
  "table": "order_items",
  "description": "รายการสินค้าภายในคำสั่งซื้อ",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "order_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> orders.id", "NOT NULL"] },
    "product_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> products.id", "NOT NULL"] },
    "quantity": { "type": "integer", "constraints": ["NOT NULL", "CHECK (quantity > 0)"] },
    "unit_price": { "type": "numeric(12,2)", "constraints": ["NOT NULL"], "note": "snapshot ราคา ณ ตอนสั่งซื้อ" }
  },
  "relations": {
    "belongs_to": ["orders", "products"]
  },
  "computed": { "subtotal": "quantity * unit_price" }
}
```

### 15.7 payments

```json
{
  "table": "payments",
  "description": "การชำระเงิน (Mockup Payment - ไม่เชื่อมต่อ Payment Gateway จริง)",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "order_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> orders.id", "UNIQUE", "NOT NULL"] },
    "amount": { "type": "numeric(12,2)", "constraints": ["NOT NULL"] },
    "method": { "type": "varchar(50)", "constraints": ["NOT NULL"], "note": "เช่น mock_credit_card, mock_bank_transfer" },
    "status": { "type": "payment_status", "constraints": ["NOT NULL", "DEFAULT 'PENDING'"] },
    "paid_at": { "type": "timestamptz", "constraints": ["NULLABLE"] },
    "verified_by": { "type": "uuid", "constraints": ["FOREIGN KEY -> users.id", "NULLABLE"], "note": "Staff ที่ตรวจสอบการชำระเงิน" }
  },
  "relations": {
    "belongs_to": "orders"
  }
}
```

---

### 15.8 reviews

```json
{
  "table": "reviews",
  "description": "รีวิวสินค้าโดยลูกค้า",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "customer_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> users.id", "NOT NULL"] },
    "product_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> products.id", "NOT NULL"] },
    "rating": { "type": "smallint", "constraints": ["NOT NULL", "CHECK (rating BETWEEN 1 AND 5)"] },
    "comment": { "type": "text", "constraints": ["NULLABLE"] },
    "created_at": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] }
  },
  "relations": {
    "belongs_to": ["users (customer)", "products"]
  },
  "constraints_extra": ["UNIQUE (customer_id, product_id) -- 1 คนรีวิวสินค้าซ้ำได้แค่ 1 ครั้ง (แก้ไขได้)"]
}
```

---

### 15.9 inventory

```json
{
  "table": "inventory",
  "description": "ข้อมูลสต็อกสินค้า แยกจาก products เพื่อรองรับ threshold และ tracking",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "product_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> products.id", "UNIQUE", "NOT NULL"] },
    "stock_quantity": { "type": "integer", "constraints": ["NOT NULL", "DEFAULT 0"] },
    "reorder_threshold": { "type": "integer", "constraints": ["NOT NULL", "DEFAULT 5"], "note": "เกณฑ์ที่ทำให้เกิด Low Stock Alert" },
    "last_updated": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] }
  },
  "relations": {
    "belongs_to": "products",
    "has_many": ["stock_alerts"]
  }
}
```

### 15.10 stock_alerts

```json
{
  "table": "stock_alerts",
  "description": "<<extend>> Manage Inventory - แจ้งเตือนเมื่อสต็อกต่ำกว่าเกณฑ์",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "product_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> products.id", "NOT NULL"] },
    "alert_date": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] },
    "message": { "type": "text", "constraints": ["NOT NULL"] },
    "is_resolved": { "type": "boolean", "constraints": ["NOT NULL", "DEFAULT false"] }
  },
  "relations": {
    "belongs_to": "products"
  }
}
```

---

### 15.11 system_logs

```json
{
  "table": "system_logs",
  "description": "บันทึกการใช้งานระบบ สำหรับ Admin ตรวจสอบ",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "user_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> users.id", "NULLABLE"] },
    "action": { "type": "varchar(255)", "constraints": ["NOT NULL"], "note": "เช่น LOGIN, UPDATE_PRODUCT, CHANGE_ROLE" },
    "timestamp": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] },
    "ip_address": { "type": "inet", "constraints": ["NULLABLE"] }
  },
  "relations": {
    "belongs_to": "users"
  }
}
```

### 15.12 security_settings

```json
{
  "table": "security_settings",
  "description": "ค่าตั้งค่าความปลอดภัยของระบบที่ Admin ปรับได้",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "setting_key": { "type": "varchar(100)", "constraints": ["UNIQUE", "NOT NULL"] },
    "setting_value": { "type": "text", "constraints": ["NOT NULL"] },
    "updated_by": { "type": "uuid", "constraints": ["FOREIGN KEY -> users.id", "NOT NULL"] },
    "updated_at": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] }
  },
  "relations": {
    "belongs_to": "users (updated_by)"
  }
}
```

### 15.13 notifications

```json
{
  "table": "notifications",
  "description": "การแจ้งเตือนที่ส่งถึงผู้ใช้งาน (Order update, Stock alert, ฯลฯ)",
  "fields": {
    "id": { "type": "uuid", "constraints": ["PRIMARY KEY", "DEFAULT gen_random_uuid()"] },
    "recipient_id": { "type": "uuid", "constraints": ["FOREIGN KEY -> users.id", "NOT NULL"] },
    "type": { "type": "notification_type", "constraints": ["NOT NULL"] },
    "message": { "type": "text", "constraints": ["NOT NULL"] },
    "is_read": { "type": "boolean", "constraints": ["NOT NULL", "DEFAULT false"] },
    "sent_at": { "type": "timestamptz", "constraints": ["NOT NULL", "DEFAULT now()"] }
  },
  "relations": {
    "belongs_to": "users (recipient)"
  }
}
```

---

### 15.14 Dashboard (Derived / View — ไม่ใช่ Table จริง)

Dashboard ไม่มีตารางเก็บข้อมูลของตัวเอง แต่เป็นการ query/aggregate จากตารางอื่นแบบ real-time (เหมาะกับ Materialized View หรือ API endpoint คำนวณสด)

```json
{
  "view": "dashboard_summary",
  "description": "ข้อมูลสรุปสำหรับ Admin (ไม่ persist เป็น table)",
  "derived_fields": {
    "daily_sales": "SUM(orders.total_amount) WHERE order_date = today AND status != 'CANCELLED'",
    "monthly_sales": "SUM(orders.total_amount) WHERE order_date within current month AND status != 'CANCELLED'",
    "top_selling_products": "GROUP BY order_items.product_id ORDER BY SUM(quantity) DESC LIMIT N",
    "user_statistics": "COUNT(users) GROUP BY role, DATE_TRUNC('day', created_at)"
  },
  "sources": ["orders", "order_items", "products", "users"]
}
```

---

### 15.15 สรุปความสัมพันธ์ระหว่างตาราง (Entity Relationship Summary)

| ตารางหลัก | ความสัมพันธ์ | ตารางที่เชื่อม | Cardinality |
|---|---|---|---|
| users | มี | carts | 1 : 0..1 |
| users | มี | orders | 1 : * |
| users | มี | reviews | 1 : * |
| users | จัดการ (staff) | products | 1 : * |
| carts | มี | cart_items | 1 : * |
| cart_items | อ้างอิง | products | * : 1 |
| orders | มี | order_items | 1 : * |
| orders | มี | payment | 1 : 1 |
| order_items | อ้างอิง | products | * : 1 |
| products | มี | inventory | 1 : 1 |
| products | มี | reviews | 1 : * |
| inventory | สร้าง | stock_alerts | 1 : * |
| users (admin) | ดูแล | users (all) | 1 : * |
| users (admin) | ตรวจสอบ | system_logs | 1 : * |
| users (admin) | ตั้งค่า | security_settings | 1 : * |
| users | รับ | notifications | 1 : * |

---

### 15.16 หมายเหตุการออกแบบ (Design Notes)

1. ใช้ `role` แทนการทำ Table Inheritance (Customer/Staff/Admin) เพื่อลด complexity ของ RLS Policy บน Supabase — กำหนดสิทธิ์ผ่าน `role` ในตาราง `users` ร่วมกับ RLS Policy per-table
2. `is_authentic` ในตาราง `products` ถูกอัปเดตโดย Staff เท่านั้น (ควบคุมด้วย RLS Policy หรือ Middleware ตรวจสอบ role = 'STAFF')
3. `is_preorder` + `expected_release_date` ในตาราง `orders` แทนการทำ subclass `PreOrder` ตาม Class Diagram (แนวทาง Single Table + Flag เพื่อความง่ายในการ query)
4. Payment เป็น Mockup — ไม่มีการเก็บข้อมูลบัตร/ธนาคารจริง ตามขอบเขตโครงการ 4 สัปดาห์
5. `unit_price` ถูก snapshot ไว้ทั้งใน `cart_items` และ `order_items` เพื่อป้องกันปัญหาราคาสินค้าเปลี่ยนหลังลูกค้าเพิ่มลงตะกร้า/สั่งซื้อไปแล้ว
6. Dashboard ไม่ persist ข้อมูล แต่คำนวณสดจากตาราง orders/order_items/products/users เพื่อความถูกต้องแบบ real-time

---

# Testing

## 16. แนวทางการทดสอบระบบ (Testing Approach)

- **Test Type**: User Acceptance Testing (UAT)
- **Tools**: Manual Testing
- **รายละเอียดการทดสอบ**: ทดสอบฟังก์ชันหลักตาม Persona (Customer, Staff, Admin) โดยบันทึกผลการทดสอบในตาราง Test Case

---

## 17. Test Case – LicenMerch

### 17.1 Customer

| รหัส | รายการทดสอบ | Precondition | ขั้นตอนการทดสอบ | Test Data | ผลที่คาดหวัง (Expected Result) | ผ่าน/ไม่ผ่าน |
|---|---|---|---|---|---|---|
| CUS-001 | สมัครสมาชิกสำเร็จ | ยังไม่มีบัญชีในระบบ | 1. เปิดหน้า Register 2. กรอก fullName, email, password 3. กด Submit | email: test01@mail.com, password: Test1234! | สมัครสำเร็จ, `users` มี record ใหม่ role=CUSTOMER, redirect ไปหน้า Login | ☐ / ☐ |
| CUS-002 | สมัครสมาชิกด้วย email ซ้ำ *(Negative)* | มี user email นี้อยู่แล้ว | กรอก email ที่ซ้ำแล้วกด Submit | email ที่มีอยู่แล้วในระบบ | ระบบแจ้ง error "อีเมลนี้ถูกใช้งานแล้ว", ไม่สร้าง record ซ้ำ | ☐ / ☐ |
| CUS-003 | สมัครสมาชิกด้วยรหัสผ่านไม่ผ่านเงื่อนไข *(Negative)* | - | กรอก password สั้น/ไม่มีตัวเลข | password: "123" | ระบบ reject พร้อมข้อความแจ้งเงื่อนไขรหัสผ่าน | ☐ / ☐ |
| CUS-004 | เข้าสู่ระบบสำเร็จ | มีบัญชีในระบบแล้ว | กรอก email/password ที่ถูกต้อง กด Login | บัญชีที่มีอยู่จริง | ได้ token, redirect ไป Homepage, session แสดงชื่อผู้ใช้ | ☐ / ☐ |
| CUS-005 | เข้าสู่ระบบด้วยรหัสผ่านผิด *(Negative)* | มีบัญชีในระบบ | กรอก email ถูก แต่ password ผิด | password ผิด | แจ้ง error "อีเมลหรือรหัสผ่านไม่ถูกต้อง", ไม่ได้ token | ☐ / ☐ |
| CUS-006 | เข้าสู่ระบบด้วย email ที่ไม่มีในระบบ *(Negative)* | - | กรอก email ที่ไม่เคยสมัคร | email สุ่ม | แจ้ง error เดียวกับรหัสผิด (ไม่บอกว่า email ไม่มีจริง เพื่อความปลอดภัย) | ☐ / ☐ |
| CUS-007 | ค้นหาสินค้าเจอผลลัพธ์ | มีสินค้าในระบบ | พิมพ์ keyword ที่ตรงกับชื่อสินค้า | keyword: "T-shirt" | แสดงรายการสินค้าที่ตรงกับ keyword | ☐ / ☐ |
| CUS-008 | ค้นหาสินค้าไม่พบผลลัพธ์ *(Negative)* | - | พิมพ์ keyword ที่ไม่มีในระบบ | keyword: "xyzxyz123" | แสดงข้อความ "ไม่พบสินค้าที่ค้นหา" ไม่ error | ☐ / ☐ |
| CUS-009 | กรองสินค้าตาม category | มีสินค้าหลาย category | เลือก category ที่มีสินค้า | category: "Anime" | แสดงเฉพาะสินค้าใน category นั้น | ☐ / ☐ |
| CUS-010 | ดูรายละเอียดสินค้า | มีสินค้า id นี้ | คลิกสินค้าเพื่อดูรายละเอียด | product_id ที่มีอยู่จริง | แสดง name, price, description, isAuthentic badge, รีวิว | ☐ / ☐ |
| CUS-011 | ดูสินค้าที่มี Authentic Badge | สินค้ามี is_authentic=true | เปิดหน้ารายละเอียดสินค้า | สินค้าที่ staff ยืนยันแท้แล้ว | แสดงป้าย "สินค้าลิขสิทธิ์แท้" ชัดเจน | ☐ / ☐ |
| CUS-012 | เพิ่มสินค้าลงตะกร้าสำเร็จ | login แล้ว, สินค้ามีสต็อกเพียงพอ | เลือกจำนวน กด "เพิ่มลงตะกร้า" | qty: 2, สต็อกคงเหลือ >= 2 | สินค้าเพิ่มใน cart_items, จำนวนตะกร้าอัปเดต | ☐ / ☐ |
| CUS-013 | เพิ่มสินค้าลงตะกร้าเกินสต็อกที่มี *(Negative)* | สต็อกเหลือน้อย | ใส่จำนวนเกินสต็อกคงเหลือ | qty: 999, สต็อกเหลือ 5 | ระบบแจ้ง error "สินค้าคงเหลือไม่เพียงพอ" ไม่เพิ่มลงตะกร้า | ☐ / ☐ |
| CUS-014 | เพิ่มสินค้าลงตะกร้าโดยไม่ได้ login *(Negative/Security)* | ไม่ได้ login | กด "เพิ่มลงตะกร้า" โดยไม่มี session | - | ระบบ redirect ไปหน้า Login (ตาม include relationship กับ Login) | ☐ / ☐ |
| CUS-015 | ลบสินค้าออกจากตะกร้า | มีสินค้าในตะกร้า | กดลบสินค้าออกจากตะกร้า | - | สินค้าถูกลบจาก cart_items, ยอดรวมอัปเดต | ☐ / ☐ |
| CUS-016 | สั่งซื้อสินค้าสำเร็จ (Checkout) | มีสินค้าในตะกร้า, login แล้ว | กด Checkout, กรอกที่อยู่จัดส่ง, ยืนยัน | ที่อยู่ครบถ้วน | สร้าง Order (status=PENDING) + Payment (status=PENDING), ตะกร้าถูกเคลียร์, ได้เลขคำสั่งซื้อ | ☐ / ☐ |
| CUS-017 | สั่งซื้อตอนตะกร้าว่าง *(Negative)* | ตะกร้าไม่มีสินค้า | กด Checkout ทั้งที่ตะกร้าว่าง | cart_items = 0 รายการ | ระบบ block พร้อมแจ้ง "ตะกร้าว่าง ไม่สามารถสั่งซื้อได้" | ☐ / ☐ |
| CUS-018 | สั่งซื้อสินค้าที่สต็อกหมดระหว่างรอ checkout *(Negative)* | สินค้าถูกคนอื่นซื้อหมดก่อน | เพิ่มลงตะกร้าไว้ก่อน แล้วสต็อกหมดพอด กด Checkout | สต็อกกลายเป็น 0 ก่อน confirm | ระบบแจ้ง error และไม่สร้าง Order ที่เกินสต็อก | ☐ / ☐ |
| CUS-019 | สั่งซื้อล่วงหน้า (Pre-Order) สำเร็จ *(extend Place Order)* | product.is_preorder_available = true | เลือกสินค้า Pre-Order, ระบุจำนวน, ยืนยัน | สินค้าที่เปิด pre-order | สร้าง Order ที่ is_preorder=true พร้อม expected_release_date | ☐ / ☐ |
| CUS-020 | สั่งซื้อล่วงหน้าสินค้าที่ยังไม่เปิด Pre-Order *(Negative)* | product.is_preorder_available = false | พยายามกดสั่ง Pre-Order สินค้าปกติ | สินค้าที่ไม่เปิด pre-order | ปุ่ม/ฟังก์ชัน Pre-Order ไม่แสดงหรือถูก reject | ☐ / ☐ |
| CUS-021 | ติดตามสถานะคำสั่งซื้อ | มี order อยู่แล้ว | เปิดหน้า "คำสั่งซื้อของฉัน" เลือก order | order_id ของตัวเอง | แสดงสถานะปัจจุบัน (PENDING/CONFIRMED/SHIPPED/...) ถูกต้อง | ☐ / ☐ |
| CUS-022 | ดูคำสั่งซื้อของผู้อื่น *(Negative/Security)* | login เป็น customer A | พยายามเข้า order_id ของ customer B ผ่าน URL ตรง | order_id ของคนอื่น | ระบบ block / แสดง 403 หรือ "ไม่พบข้อมูล" | ☐ / ☐ |
| CUS-023 | เขียนรีวิวสินค้าสำเร็จ | login แล้ว, เคยซื้อสินค้านี้ | ให้คะแนน 1-5 พร้อมคอมเมนต์ กด Submit | rating: 5, comment: "สินค้าดีมาก" | บันทึกใน `reviews`, แสดงผลใต้สินค้าทันที | ☐ / ☐ |
| CUS-024 | ให้คะแนนรีวิวนอกช่วงที่กำหนด *(Negative)* | login แล้ว | ส่ง rating นอกช่วง 1-5 | rating: 0 หรือ 8 | ระบบ reject ด้วย CHECK constraint / validation error | ☐ / ☐ |
| CUS-025 | รีวิวสินค้าที่ไม่เคยซื้อ *(Negative)* | login แล้ว, ไม่เคยสั่งซื้อสินค้านี้ | พยายามรีวิวสินค้าที่ไม่เคยซื้อ | product ที่ไม่มีประวัติสั่งซื้อ | ระบบ block พร้อมแจ้งเหตุผล (ตาม policy ร้าน ถ้ากำหนดว่าต้องซื้อก่อนรีวิว) | ☐ / ☐ |
| CUS-026 | รีวิวสินค้าซ้ำ *(Negative)* | เคยรีวิวสินค้านี้แล้ว | พยายามส่งรีวิวซ้ำสินค้าเดิม | product เดิมที่รีวิวไปแล้ว | ระบบแจ้ง "คุณรีวิวสินค้านี้แล้ว" (ตาม UNIQUE constraint) หรือเปลี่ยนเป็นแก้ไขรีวิวเดิม | ☐ / ☐ |

---

### 17.2 Staff

| รหัส | รายการทดสอบ | Precondition | ขั้นตอนการทดสอบ | Test Data | ผลที่คาดหวัง (Expected Result) | ผ่าน/ไม่ผ่าน |
|---|---|---|---|---|---|---|
| STF-001 | เพิ่มสินค้าใหม่สำเร็จ | login เป็น Staff | กรอกข้อมูลสินค้าครบ กด Save | name, price, sku, category ครบ | บันทึกใน `products`, สถานะ ACTIVE | ☐ / ☐ |
| STF-002 | เพิ่มสินค้าด้วย SKU ซ้ำ *(Negative)* | มี SKU นี้อยู่แล้ว | กรอก SKU ที่ซ้ำ กด Save | sku ที่มีอยู่แล้ว | ระบบแจ้ง error "SKU ซ้ำ" ไม่บันทึก | ☐ / ☐ |
| STF-003 | ยืนยัน Authentic Badge ให้สินค้า | มีสินค้าที่ยังไม่ยืนยัน | เปิดสินค้า ติ๊ก is_authentic=true กด Save | product ที่ตรวจสอบแล้วว่าแท้ | `products.is_authentic` = true, แสดงป้ายในหน้า Customer | ☐ / ☐ |
| STF-004 | แก้ไขราคา/ข้อมูลสินค้า | มีสินค้าอยู่แล้ว | แก้ price หรือ description กด Save | ราคาใหม่ | อัปเดตข้อมูลใน `products`, updated_at เปลี่ยน | ☐ / ☐ |
| STF-005 | ดูรายการคำสั่งซื้อใหม่ | มี order ที่ยังไม่ตรวจสอบ | เปิดหน้า Order List | - | แสดงรายการ order พร้อมสถานะปัจจุบัน เรียงจากใหม่สุด | ☐ / ☐ |
| STF-006 | ตรวจสอบการชำระเงินสำเร็จ *(include Check Orders)* | มี payment status=PENDING | เปิด order เลือก verify payment | payment ที่รอตรวจสอบ | payment.status=PAID, order.status=CONFIRMED, ลูกค้าได้รับ notification | ☐ / ☐ |
| STF-007 | ตรวจสอบการชำระเงินที่ล้มเหลว *(Negative)* | payment ไม่สำเร็จจริง | Staff กด reject/verify ผลเป็น fail | payment mock ที่ fail | payment.status=FAILED, order ไม่ถูกเปลี่ยนเป็น CONFIRMED | ☐ / ☐ |
| STF-008 | อัปเดตสต็อกสินค้า (เพิ่ม/ลด) | มีสินค้าในระบบ | ปรับจำนวนสต็อก กด Save | qty ใหม่ | `inventory.stock_quantity` อัปเดตถูกต้อง | ☐ / ☐ |
| STF-009 | อัปเดตสต็อกเป็นค่าติดลบ *(Negative)* | - | กรอกจำนวนสต็อกเป็นค่าลบ | qty: -5 | ระบบ reject ด้วย CHECK constraint (stock_quantity >= 0) | ☐ / ☐ |
| STF-010 | แจ้งเตือนสต็อกใกล้หมดอัตโนมัติ *(extend Manage Inventory)* | stock_quantity ใกล้ reorder_threshold | ลดสต็อกจนต่ำกว่าเกณฑ์ | stock ต่ำกว่า threshold ที่ตั้งไว้ | ระบบสร้าง record ใน `stock_alerts` และส่ง Notification ถึง Staff อัตโนมัติ | ☐ / ☐ |
| STF-011 | จัดการข้อมูลสินค้าโดยไม่มีสิทธิ์ Staff *(Negative/Security)* | login เป็น Customer | พยายามเข้าหน้า Manage Product | บัญชี role=CUSTOMER | ระบบปฏิเสธ (403 Forbidden) ไม่แสดงหน้าจัดการสินค้า | ☐ / ☐ |

---

### 17.3 Admin

| รหัส | รายการทดสอบ | Precondition | ขั้นตอนการทดสอบ | Test Data | ผลที่คาดหวัง (Expected Result) | ผ่าน/ไม่ผ่าน |
|---|---|---|---|---|---|---|
| ADM-001 | เปลี่ยนสิทธิ์ผู้ใช้งานสำเร็จ | login เป็น Admin | เลือก user เปลี่ยน role กด Save | เปลี่ยน CUSTOMER -> STAFF | `users.role` อัปเดต, user นั้นเข้าใช้ฟีเจอร์ Staff ได้ทันที | ☐ / ☐ |
| ADM-002 | เปลี่ยน role ตัวเองเป็นสิทธิ์ต่ำกว่า *(Negative/Security)* | login เป็น Admin คนเดียวในระบบ | พยายามลด role ตัวเองจาก ADMIN | - | ระบบ block ป้องกันไม่ให้ระบบไม่มี Admin เหลือ | ☐ / ☐ |
| ADM-003 | ตั้งค่าความปลอดภัยของระบบ | login เป็น Admin | แก้ไข security setting (เช่น session timeout) กด Save | setting_key/value ใหม่ | บันทึกใน `security_settings`, `updated_by` = admin คนนั้น | ☐ / ☐ |
| ADM-004 | ตรวจสอบ System Logs | มี log เกิดขึ้นจากการใช้งานจริง | เปิดหน้า System Logs | - | แสดงรายการ log เรียงตามเวลา, กรองตาม user/action ได้ | ☐ / ☐ |
| ADM-005 | ดู Dashboard ยอดขายรายวัน/รายเดือน | มี order ที่ status != CANCELLED | เปิดหน้า Dashboard | - | แสดงยอดขายวันนี้/เดือนนี้ถูกต้องตรงกับผลรวมจาก orders | ☐ / ☐ |
| ADM-006 | ดูสินค้าขายดีใน Dashboard | มีหลาย order_items | เปิด Dashboard ดูส่วน Top Selling | - | แสดงสินค้าที่มียอดขาย (SUM quantity) สูงสุดเรียงลำดับถูกต้อง | ☐ / ☐ |
| ADM-007 | ดูสถิติผู้ใช้งานใน Dashboard | มี user หลาย role | เปิด Dashboard ดูส่วน User Statistics | - | แสดงจำนวนผู้ใช้แยกตาม role/ช่วงเวลาถูกต้อง | ☐ / ☐ |
| ADM-008 | เข้าถึงหน้า Admin โดยไม่มีสิทธิ์ *(Negative/Security)* | login เป็น Staff หรือ Customer | พยายามเข้าหน้า Admin Dashboard/User Roles | บัญชี role != ADMIN | ระบบปฏิเสธ (403) redirect กลับหน้าที่เหมาะสม | ☐ / ☐ |

---

### 17.4 Authorization / Security (ทดสอบข้าม Role)

| รหัส | รายการทดสอบ | Precondition | ขั้นตอนการทดสอบ | Test Data | ผลที่คาดหวัง | ผ่าน/ไม่ผ่าน |
|---|---|---|---|---|---|---|
| SEC-001 | เรียก API โดยไม่มี JWT Token | - | ยิง request ตรงไปที่ API endpoint ที่ต้อง auth โดยไม่แนบ token | เช่น POST /api/orders | Middleware ปฏิเสธด้วย 401 Unauthorized | ☐ / ☐ |
| SEC-002 | เรียก API ด้วย Token หมดอายุ | มี token ที่ expired | แนบ expired token เรียก API | expired JWT | ระบบตอบ 401 และบังคับ login ใหม่ | ☐ / ☐ |
| SEC-003 | Customer เรียก API เฉพาะ Staff โดยตรง (bypass UI) | login เป็น Customer | ยิง PATCH /api/products/:id ตรงๆ | token ของ Customer | Middleware/RLS ปฏิเสธ 403 แม้ UI จะไม่แสดงปุ่มนี้ | ☐ / ☐ |
| SEC-004 | Staff เรียก API เปลี่ยน role ผู้ใช้ (Admin only) | login เป็น Staff | ยิง PATCH /api/users/:id/role | token ของ Staff | ถูกปฏิเสธ 403 เพราะไม่ใช่สิทธิ์ Admin | ☐ / ☐ |
| SEC-005 | ตรวจสอบ Row Level Security ของ orders | login เป็น Customer A | Query orders ผ่าน Supabase client โดยตรง | customer_id ของตนเอง vs คนอื่น | เห็นเฉพาะ order ของตนเอง แม้ query แบบไม่กรอง WHERE เอง | ☐ / ☐ |

---

### 17.5 Integration Test (ข้าม Role / End-to-End Flow)

| รหัส | รายการทดสอบ | Precondition | ขั้นตอนการทดสอบ | ผลที่คาดหวัง | ผ่าน/ไม่ผ่าน |
|---|---|---|---|---|---|
| INT-001 | Flow: ลูกค้าสั่งซื้อ → Staff ยืนยันชำระเงิน → ลูกค้าเห็นสถานะอัปเดต | มี order ใหม่จาก Customer | 1. Customer checkout 2. Staff verify payment 3. Customer เปิดดู order เดิม | order.status เปลี่ยนจาก PENDING -> CONFIRMED ให้เห็นตรงกันทั้ง 2 ฝั่ง แบบ real-time/refresh | ☐ / ☐ |
| INT-002 | Flow: สต็อกต่ำ → StockAlert ถูกสร้าง → Staff ได้รับ Notification | stock ใกล้ threshold | ลดสต็อกให้ต่ำกว่าเกณฑ์ผ่านคำสั่งซื้อจริงของลูกค้า | เกิด `stock_alerts` record ใหม่ และ Staff เห็น notification ทันที | ☐ / ☐ |
| INT-003 | Flow: Order จริงจากลูกค้า → ยอดขายไปปรากฏใน Admin Dashboard ถูกต้อง | Order ถูก CONFIRMED แล้ว | Customer สั่งซื้อสำเร็จ ตรวจว่า order ไม่ถูก CANCELLED | Admin เปิด Dashboard เห็นยอดขายวันนี้/เดือนนี้เพิ่มขึ้นตรงกับยอด order นั้น | ☐ / ☐ |
| INT-004 | Flow: สินค้าที่ Staff ยืนยัน Authentic Badge แสดงผลถูกต้องฝั่ง Customer | Staff เพิ่งอัปเดต is_authentic=true | Customer เปิดหน้ารายละเอียดสินค้าเดิมทันทีหลัง Staff บันทึก | เห็นป้าย Authentic Badge โดยไม่ต้อง cache ค้าง | ☐ / ☐ |
| INT-005 | Flow: Pre-Order → ถึงกำหนด release date → สถานะอัปเดต/แจ้งเตือนลูกค้า | มี order ที่ is_preorder=true | จำลองวันที่ถึง expected_release_date | ลูกค้าได้รับ Notification ว่าสินค้าพร้อมจัดส่ง/สถานะ order เปลี่ยนแปลงตามที่ออกแบบ | ☐ / ☐ |
| INT-006 | Flow: ยกเลิกคำสั่งซื้อ → คืนสต็อกกลับเข้าระบบ | order ที่จองสต็อกไว้แล้ว | Customer หรือ Staff ยกเลิก order (status=CANCELLED) | `inventory.stock_quantity` เพิ่มกลับเท่ากับจำนวนที่ถูกจองไว้ | ☐ / ☐ |

---

### 17.6 สรุปจำนวน Test Case

| หมวดหมู่ | จำนวนเคส | Positive | Negative/Security |
|---|---|---|---|
| Customer | 26 | 16 | 10 |
| Staff | 11 | 7 | 4 |
| Admin | 8 | 6 | 2 |
| Security (ข้าม Role) | 5 | 0 | 5 |
| Integration | 6 | 6 | 0 |
| **รวม** | **56** | **35** | **21** |
