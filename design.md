# Design Document: Aapno Rasto (આપણો રસ્તો)

## Overview

Aapno Rasto is an enterprise-grade civic complaint management platform built on a modern three-tier architecture. The system consists of a React-based frontend deployed on Netlify, a Node.js/Express backend API deployed on Render, and a Supabase PostgreSQL database with real-time capabilities. The platform leverages Supabase Realtime for live updates, Leaflet.js for interactive mapping, and implements comprehensive security measures including JWT authentication, rate limiting, and fraud detection through EXIF metadata analysis.

The system serves three distinct user roles with specialized interfaces:
- **Citizens**: Mobile-first complaint submission with live camera capture and GPS validation
- **Engineers**: Field-optimized work order management with GPS verification and safety protocols
- **Administrators**: Comprehensive dashboard with real-time map visualization, assignment capabilities, and approval workflows

Key architectural decisions:
- Supabase Realtime for zero-latency updates across all clients
- Leaflet.js for open-source mapping (avoiding Google Maps licensing)
- JWT-based stateless authentication for scalability
- EXIF metadata extraction for fraud detection and location verification
- Reward points system with voucher generation to incentivize civic participation


## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        CitizenUI[Citizen Web App<br/>React + Vite]
        EngineerUI[Engineer Web App<br/>React + Vite]
        AdminUI[Admin Dashboard<br/>React + Vite]
    end
    
    subgraph "CDN Layer"
        Netlify[Netlify CDN<br/>Static Hosting]
    end
    
    subgraph "API Layer"
        API[Express API Server<br/>Node.js + JWT Auth]
        RateLimit[Rate Limiter<br/>Express Middleware]
        AuthMiddleware[Auth Middleware<br/>JWT Validation]
    end
    
    subgraph "Service Layer"
        ComplaintService[Complaint Service]
        AuthService[Auth Service]
        EmailService[Email Service<br/>Nodemailer]
        RewardService[Reward Service]
        FraudService[Fraud Detection<br/>EXIF Analysis]
        VoucherService[Voucher Generator<br/>PDF + QR Code]
    end
    
    subgraph "Data Layer - Supabase"
        PostgreSQL[(PostgreSQL<br/>Database)]
        Storage[Supabase Storage<br/>Image Buckets]
        Realtime[Supabase Realtime<br/>WebSocket Subscriptions]
    end
    
    subgraph "External Services"
        SMTP[SMTP Server<br/>Email Delivery]
        LeafletTiles[OpenStreetMap<br/>Map Tiles]
    end
    
    CitizenUI --> Netlify
    EngineerUI --> Netlify
    AdminUI --> Netlify
    
    Netlify --> API
    API --> RateLimit
    RateLimit --> AuthMiddleware
    AuthMiddleware --> ComplaintService
    AuthMiddleware --> AuthService
    AuthMiddleware --> RewardService
    
    ComplaintService --> FraudService
    ComplaintService --> PostgreSQL
    ComplaintService --> Storage
    ComplaintService --> Realtime
    
    AuthService --> PostgreSQL
    AuthService --> EmailService
    
    RewardService --> PostgreSQL
    RewardService --> VoucherService
    
    EmailService --> SMTP
    VoucherService --> Storage
    
    Realtime -.Real-time Updates.-> CitizenUI
    Realtime -.Real-time Updates.-> EngineerUI
    Realtime -.Real-time Updates.-> AdminUI
    
    AdminUI --> LeafletTiles
    
    style Netlify fill:#00C7B7
    style API fill:#68A063
    style PostgreSQL fill:#3ECF8E
    style Realtime fill:#3ECF8E
    style Storage fill:#3ECF8E
```

### Architecture Layers

**1. Client Layer (Frontend)**
- Three separate React applications with shared component library
- Vite for fast development and optimized production builds
- Tailwind CSS for consistent styling across all interfaces
- Context API for state management (AuthContext, ComplaintContext, MapContext)
- React Router for client-side routing
- Leaflet.js for map rendering with custom marker components

**2. CDN Layer**
- Netlify hosts static assets with global CDN distribution
- Automatic HTTPS with SSL certificates
- Environment-based configuration for API endpoints
- Optimized asset delivery with compression and caching

**3. API Layer (Backend)**
- Express.js REST API with modular route structure
- JWT-based authentication middleware
- Rate limiting middleware (100 requests/minute per user)
- Input validation and sanitization middleware
- CORS configuration for frontend origins
- Error handling middleware with structured responses

**4. Service Layer**
- Business logic encapsulated in service modules
- Complaint Service: CRUD operations, status management, assignment logic
- Auth Service: Registration, login, OTP generation/validation, password hashing
- Email Service: Template-based email generation, SMTP integration
- Reward Service: Points calculation, balance management, voucher generation
- Fraud Service: EXIF extraction, GPS validation, timestamp verification
- Voucher Service: PDF generation, QR code creation, unique code generation

**5. Data Layer**
- Supabase PostgreSQL for relational data with Row Level Security (RLS)
- Supabase Storage for image files with signed URL access
- Supabase Realtime for WebSocket-based live updates
- Database migrations for schema version control
- Automated backups and point-in-time recovery


## Components and Interfaces

### Frontend Components

#### Citizen Application Components

**ComplaintForm Component**
```typescript
interface ComplaintFormProps {
  onSubmit: (complaint: ComplaintData) => Promise<void>;
  categories: Category[];
}

interface ComplaintData {
  title: string;
  description: string;
  category: string;
  photo: File;
  latitude: number;
  longitude: number;
  exifMetadata: ExifData;
}

interface ExifData {
  timestamp: string;
  gpsLatitude?: number;
  gpsLongitude?: number;
  cameraMake?: string;
  cameraModel?: string;
  software?: string;
}
```

**CameraCapture Component**
```typescript
interface CameraCaptureProps {
  onCapture: (imageData: CapturedImage) => void;
  onError: (error: Error) => void;
}

interface CapturedImage {
  blob: Blob;
  dataUrl: string;
  exifData: ExifData;
  gpsCoordinates: GPSCoordinates;
}

interface GPSCoordinates {
  latitude: number;
  longitude: number;
  accuracy: number;
  timestamp: number;
}
```

**ComplaintTracker Component**
```typescript
interface ComplaintTrackerProps {
  trackingId: string;
}

interface ComplaintStatus {
  id: string;
  trackingId: string;
  status: 'Pending' | 'Assigned' | 'In Progress' | 'Completed' | 'Rejected';
  createdAt: string;
  updatedAt: string;
  assignedEngineer?: string;
  resolutionPhotos?: string[];
  rewardPoints?: number;
}
```

**RewardsDashboard Component**
```typescript
interface RewardsDashboardProps {
  userId: string;
}

interface RewardsData {
  totalPoints: number;
  availablePoints: number;
  redeemedVouchers: Voucher[];
  complaintHistory: ComplaintSummary[];
}

interface Voucher {
  id: string;
  code: string;
  qrCode: string;
  pdfUrl: string;
  serviceType: string;
  value: number;
  expiryDate: string;
  status: 'Active' | 'Redeemed' | 'Expired';
}
```

#### Engineer Application Components

**VerificationQueue Component**
```typescript
interface VerificationQueueProps {
  engineerId: string;
}

interface WorkOrder {
  id: string;
  complaintId: string;
  title: string;
  category: string;
  description: string;
  location: GPSCoordinates;
  photoUrl: string;
  status: string;
  slaDeadline: string;
  urgency: 'Low' | 'Medium' | 'High' | 'Critical';
  assignedAt: string;
}
```

**WorkOrderDetail Component**
```typescript
interface WorkOrderDetailProps {
  workOrder: WorkOrder;
  onStatusUpdate: (status: string) => Promise<void>;
  onPhotoUpload: (photo: File) => Promise<void>;
}

interface SafetyChecklist {
  items: SafetyChecklistItem[];
  completedAt?: string;
  completedBy?: string;
}

interface SafetyChecklistItem {
  id: string;
  description: string;
  checked: boolean;
  required: boolean;
}
```

**FieldPhotoUpload Component**
```typescript
interface FieldPhotoUploadProps {
  workOrderId: string;
  onUpload: (photo: FieldPhoto) => Promise<void>;
}

interface FieldPhoto {
  file: File;
  gpsCoordinates: GPSCoordinates;
  exifData: ExifData;
  timestamp: string;
  notes?: string;
}
```

#### Administrator Application Components

**AdminDashboard Component**
```typescript
interface AdminDashboardProps {
  refreshInterval?: number;
}

interface DashboardStats {
  totalComplaints: number;
  pendingComplaints: number;
  inProgressComplaints: number;
  completedComplaints: number;
  averageResolutionTime: number;
  slaComplianceRate: number;
  categoryBreakdown: CategoryStats[];
  urgencyBreakdown: UrgencyStats[];
}

interface CategoryStats {
  category: string;
  count: number;
  percentage: number;
}
```

**LiveComplaintsTable Component**
```typescript
interface LiveComplaintsTableProps {
  filters: TableFilters;
  onRowClick: (complaint: Complaint) => void;
}

interface TableFilters {
  status?: string[];
  category?: string[];
  urgency?: string[];
  dateRange?: DateRange;
  searchQuery?: string;
}

interface Complaint {
  id: string;
  trackingId: string;
  anonymizedCitizenId: string;
  title: string;
  category: string;
  status: string;
  urgency: string;
  location: GPSCoordinates;
  photoUrl: string;
  assignedEngineer?: string;
  createdAt: string;
  updatedAt: string;
  slaDeadline: string;
}
```

**RealTimeMap Component**
```typescript
interface RealTimeMapProps {
  complaints: Complaint[];
  filters: MapFilters;
  showHeatmap: boolean;
  onMarkerClick: (complaint: Complaint) => void;
}

interface MapFilters {
  categories: string[];
  statuses: string[];
  urgencies: string[];
}

interface MapMarker {
  id: string;
  position: [number, number];
  color: 'red' | 'yellow' | 'green';
  complaint: Complaint;
}
```

**EngineerAssignment Component**
```typescript
interface EngineerAssignmentProps {
  complaint: Complaint;
  onAssign: (engineerId: string) => Promise<void>;
}

interface Engineer {
  id: string;
  name: string;
  activeWorkOrders: number;
  specializations: string[];
  currentLocation?: GPSCoordinates;
  availability: 'Available' | 'Busy' | 'Offline';
}
```

**CompletionApproval Component**
```typescript
interface CompletionApprovalProps {
  complaint: Complaint;
  onApprove: (approvalData: ApprovalData) => Promise<void>;
  onReject: (rejectionNotes: string) => Promise<void>;
}

interface ApprovalData {
  resolutionPhotos: string[];
  safetyChecklist: SafetyChecklist;
  adminNotes?: string;
  rewardPoints: number;
}
```

### Backend API Interfaces

#### Authentication Endpoints

```typescript
// POST /api/auth/register
interface RegisterRequest {
  email: string;
  password: string;
  name: string;
}

interface RegisterResponse {
  message: string;
  otpSent: boolean;
}

// POST /api/auth/verify-otp
interface VerifyOTPRequest {
  email: string;
  otp: string;
}

interface VerifyOTPResponse {
  token: string;
  user: {
    id: string;
    email: string;
    name: string;
    role: 'citizen' | 'engineer' | 'admin';
  };
}

// POST /api/auth/login
interface LoginRequest {
  email: string;
  password: string;
}

interface LoginResponse {
  token: string;
  user: {
    id: string;
    email: string;
    name: string;
    role: string;
  };
}
```

#### Complaint Endpoints

```typescript
// POST /api/complaints
interface CreateComplaintRequest {
  title: string;
  description: string;
  category: string;
  photo: File;
  latitude: number;
  longitude: number;
  exifMetadata: ExifData;
}

interface CreateComplaintResponse {
  trackingId: string;
  complaint: Complaint;
  message: string;
}

// GET /api/complaints/:trackingId
interface GetComplaintResponse {
  complaint: Complaint;
  statusHistory: StatusUpdate[];
}

// GET /api/complaints
interface ListComplaintsRequest {
  status?: string;
  category?: string;
  urgency?: string;
  page?: number;
  limit?: number;
}

interface ListComplaintsResponse {
  complaints: Complaint[];
  total: number;
  page: number;
  totalPages: number;
}

// PATCH /api/complaints/:id/status
interface UpdateStatusRequest {
  status: string;
  notes?: string;
  photos?: File[];
}

interface UpdateStatusResponse {
  complaint: Complaint;
  message: string;
}
```

#### Engineer Endpoints

```typescript
// GET /api/engineer/work-orders
interface GetWorkOrdersResponse {
  workOrders: WorkOrder[];
  total: number;
}

// POST /api/engineer/work-orders/:id/accept
interface AcceptWorkOrderResponse {
  workOrder: WorkOrder;
  message: string;
}

// POST /api/engineer/work-orders/:id/upload-photo
interface UploadFieldPhotoRequest {
  photo: File;
  gpsCoordinates: GPSCoordinates;
  notes?: string;
}

interface UploadFieldPhotoResponse {
  photoUrl: string;
  fraudCheckPassed: boolean;
  message: string;
}

// POST /api/engineer/work-orders/:id/complete
interface CompleteWorkOrderRequest {
  safetyChecklist: SafetyChecklist;
  resolutionPhotos: string[];
  completionNotes?: string;
}

interface CompleteWorkOrderResponse {
  workOrder: WorkOrder;
  message: string;
}
```

#### Admin Endpoints

```typescript
// GET /api/admin/dashboard/stats
interface GetDashboardStatsResponse {
  stats: DashboardStats;
  lastUpdated: string;
}

// POST /api/admin/complaints/:id/assign
interface AssignEngineerRequest {
  engineerId: string;
  urgency?: string;
  notes?: string;
}

interface AssignEngineerResponse {
  complaint: Complaint;
  engineer: Engineer;
  message: string;
}

// POST /api/admin/complaints/:id/approve
interface ApproveComplaintRequest {
  resolutionPhotos: string[];
  adminNotes?: string;
}

interface ApproveComplaintResponse {
  complaint: Complaint;
  rewardPointsCredited: number;
  message: string;
}

// POST /api/admin/complaints/:id/reject
interface RejectComplaintRequest {
  rejectionNotes: string;
}

interface RejectComplaintResponse {
  complaint: Complaint;
  message: string;
}

// GET /api/admin/engineers
interface ListEngineersResponse {
  engineers: Engineer[];
  total: number;
}
```

#### Rewards Endpoints

```typescript
// GET /api/rewards/balance
interface GetRewardsBalanceResponse {
  totalPoints: number;
  availablePoints: number;
  redeemedPoints: number;
}

// POST /api/rewards/redeem
interface RedeemVoucherRequest {
  serviceType: string;
  pointsToRedeem: number;
}

interface RedeemVoucherResponse {
  voucher: Voucher;
  remainingPoints: number;
  message: string;
}

// GET /api/rewards/vouchers
interface ListVouchersResponse {
  vouchers: Voucher[];
  total: number;
}
```


## Data Models

### Database Schema

#### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL CHECK (role IN ('citizen', 'engineer', 'admin')),
  anonymized_id VARCHAR(100) UNIQUE NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  last_login TIMESTAMP WITH TIME ZONE,
  is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_anonymized_id ON users(anonymized_id);
```

#### OTP Table
```sql
CREATE TABLE otps (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email VARCHAR(255) NOT NULL,
  otp_code VARCHAR(6) NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
  is_used BOOLEAN DEFAULT FALSE,
  verified_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_otps_email ON otps(email);
CREATE INDEX idx_otps_expires_at ON otps(expires_at);
```

#### Complaints Table
```sql
CREATE TABLE complaints (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  tracking_id VARCHAR(50) UNIQUE NOT NULL,
  citizen_id UUID NOT NULL REFERENCES users(id),
  title VARCHAR(255) NOT NULL,
  description TEXT NOT NULL,
  category VARCHAR(50) NOT NULL CHECK (category IN ('Garbage', 'Street Light', 'Road', 'Water', 'Drainage', 'Public Safety', 'Stray Dog')),
  status VARCHAR(50) NOT NULL DEFAULT 'Pending' CHECK (status IN ('Pending', 'Assigned', 'In Progress', 'Pending Approval', 'Completed', 'Rejected')),
  urgency VARCHAR(50) DEFAULT 'Medium' CHECK (urgency IN ('Low', 'Medium', 'High', 'Critical')),
  latitude DECIMAL(10, 8) NOT NULL,
  longitude DECIMAL(11, 8) NOT NULL,
  photo_url TEXT NOT NULL,
  exif_metadata JSONB,
  assigned_engineer_id UUID REFERENCES users(id),
  assigned_at TIMESTAMP WITH TIME ZONE,
  sla_deadline TIMESTAMP WITH TIME ZONE,
  completed_at TIMESTAMP WITH TIME ZONE,
  approved_at TIMESTAMP WITH TIME ZONE,
  approved_by UUID REFERENCES users(id),
  fraud_flag BOOLEAN DEFAULT FALSE,
  fraud_reason TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_complaints_tracking_id ON complaints(tracking_id);
CREATE INDEX idx_complaints_citizen_id ON complaints(citizen_id);
CREATE INDEX idx_complaints_status ON complaints(status);
CREATE INDEX idx_complaints_category ON complaints(category);
CREATE INDEX idx_complaints_assigned_engineer ON complaints(assigned_engineer_id);
CREATE INDEX idx_complaints_location ON complaints USING GIST (ll_to_earth(latitude, longitude));
CREATE INDEX idx_complaints_created_at ON complaints(created_at DESC);
```

#### Work Orders Table
```sql
CREATE TABLE work_orders (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  complaint_id UUID NOT NULL REFERENCES complaints(id),
  engineer_id UUID NOT NULL REFERENCES users(id),
  status VARCHAR(50) NOT NULL DEFAULT 'Assigned' CHECK (status IN ('Assigned', 'Accepted', 'In Progress', 'Completed', 'Rejected')),
  accepted_at TIMESTAMP WITH TIME ZONE,
  started_at TIMESTAMP WITH TIME ZONE,
  completed_at TIMESTAMP WITH TIME ZONE,
  completion_notes TEXT,
  safety_checklist JSONB,
  resolution_photos JSONB,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_work_orders_complaint_id ON work_orders(complaint_id);
CREATE INDEX idx_work_orders_engineer_id ON work_orders(engineer_id);
CREATE INDEX idx_work_orders_status ON work_orders(status);
```

#### Resolution Photos Table
```sql
CREATE TABLE resolution_photos (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  work_order_id UUID NOT NULL REFERENCES work_orders(id),
  photo_url TEXT NOT NULL,
  latitude DECIMAL(10, 8) NOT NULL,
  longitude DECIMAL(11, 8) NOT NULL,
  exif_metadata JSONB,
  gps_validation_passed BOOLEAN DEFAULT TRUE,
  distance_from_complaint DECIMAL(10, 2),
  uploaded_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_resolution_photos_work_order ON resolution_photos(work_order_id);
```

#### Reward Points Table
```sql
CREATE TABLE reward_points (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  citizen_id UUID NOT NULL REFERENCES users(id),
  complaint_id UUID REFERENCES complaints(id),
  points INTEGER NOT NULL,
  transaction_type VARCHAR(50) NOT NULL CHECK (transaction_type IN ('Earned', 'Redeemed', 'Expired')),
  description TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_reward_points_citizen_id ON reward_points(citizen_id);
CREATE INDEX idx_reward_points_complaint_id ON reward_points(complaint_id);
```

#### Vouchers Table
```sql
CREATE TABLE vouchers (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  citizen_id UUID NOT NULL REFERENCES users(id),
  voucher_code VARCHAR(50) UNIQUE NOT NULL,
  qr_code_url TEXT NOT NULL,
  pdf_url TEXT NOT NULL,
  service_type VARCHAR(100) NOT NULL,
  points_redeemed INTEGER NOT NULL,
  value DECIMAL(10, 2) NOT NULL,
  status VARCHAR(50) NOT NULL DEFAULT 'Active' CHECK (status IN ('Active', 'Redeemed', 'Expired')),
  issued_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
  redeemed_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_vouchers_citizen_id ON vouchers(citizen_id);
CREATE INDEX idx_vouchers_code ON vouchers(voucher_code);
CREATE INDEX idx_vouchers_status ON vouchers(status);
```

#### Messages Table
```sql
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  work_order_id UUID NOT NULL REFERENCES work_orders(id),
  sender_id UUID NOT NULL REFERENCES users(id),
  sender_role VARCHAR(50) NOT NULL,
  message TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  read_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_messages_work_order ON messages(work_order_id);
CREATE INDEX idx_messages_sender ON messages(sender_id);
```

#### Status History Table
```sql
CREATE TABLE status_history (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  complaint_id UUID NOT NULL REFERENCES complaints(id),
  old_status VARCHAR(50),
  new_status VARCHAR(50) NOT NULL,
  changed_by UUID REFERENCES users(id),
  changed_by_role VARCHAR(50),
  notes TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_status_history_complaint ON status_history(complaint_id);
CREATE INDEX idx_status_history_created_at ON status_history(created_at DESC);
```

### Data Model Relationships

```mermaid
erDiagram
    USERS ||--o{ COMPLAINTS : "submits"
    USERS ||--o{ WORK_ORDERS : "assigned to"
    USERS ||--o{ REWARD_POINTS : "earns"
    USERS ||--o{ VOUCHERS : "redeems"
    USERS ||--o{ MESSAGES : "sends"
    
    COMPLAINTS ||--|| WORK_ORDERS : "generates"
    COMPLAINTS ||--o{ STATUS_HISTORY : "tracks"
    COMPLAINTS ||--o{ REWARD_POINTS : "awards"
    
    WORK_ORDERS ||--o{ RESOLUTION_PHOTOS : "contains"
    WORK_ORDERS ||--o{ MESSAGES : "discusses"
    
    USERS {
        uuid id PK
        string email UK
        string password_hash
        string name
        string role
        string anonymized_id UK
        timestamp created_at
    }
    
    COMPLAINTS {
        uuid id PK
        string tracking_id UK
        uuid citizen_id FK
        string title
        string category
        string status
        decimal latitude
        decimal longitude
        string photo_url
        jsonb exif_metadata
        uuid assigned_engineer_id FK
        timestamp sla_deadline
    }
    
    WORK_ORDERS {
        uuid id PK
        uuid complaint_id FK
        uuid engineer_id FK
        string status
        jsonb safety_checklist
        jsonb resolution_photos
    }
    
    REWARD_POINTS {
        uuid id PK
        uuid citizen_id FK
        uuid complaint_id FK
        integer points
        string transaction_type
    }
    
    VOUCHERS {
        uuid id PK
        uuid citizen_id FK
        string voucher_code UK
        string service_type
        integer points_redeemed
        string status
    }
```

### Data Validation Rules

**Complaint Validation**
- Title: 10-200 characters, required
- Description: 20-1000 characters, required
- Category: Must be one of predefined categories
- Photo: JPEG/PNG format, max 10MB, required
- GPS Coordinates: Valid latitude (-90 to 90), longitude (-180 to 180), required
- EXIF Metadata: Must contain timestamp, optional GPS data

**User Validation**
- Email: Valid Gmail format, unique
- Password: Minimum 8 characters, must contain uppercase, lowercase, number, special character
- Name: 2-100 characters, required
- Role: Must be 'citizen', 'engineer', or 'admin'

**OTP Validation**
- Code: Exactly 6 digits
- Expiry: 10 minutes from generation
- Single use only

**Reward Points Validation**
- Points per completed complaint: 10
- Minimum points for voucher redemption: 20
- Points cannot be negative

**Voucher Validation**
- Code: Unique alphanumeric, 12 characters
- Service types: property_tax, water_bill, electricity_bill, rto_services, municipal_services
- Expiry: 90 days from issuance


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection Analysis

After analyzing all acceptance criteria, I've identified the following redundancies and consolidations:

**Redundant Properties Eliminated:**
- 5.3 (storing category) is covered by 4.6 (complaint creation with all fields)
- 7.1 (confirmation email) is covered by 6.2 (tracking ID communication)
- 18.3 (assignment email) is covered by 7.2 (assignment notification)
- 21.3 (points in email) is covered by 7.3 (completion email content)

**Combined Properties:**
- 15.4, 15.5, 15.6 combined into single property about marker colors based on status
- 24.2, 24.3, 24.4 combined into single property about real-time broadcasts
- 25.2, 25.3 combined into single property about image storage with access controls

### Authentication and Security Properties

**Property 1: OTP Generation and Delivery**
*For any* valid Gmail address, when an OTP is requested, the system should generate a 6-digit code, set a 10-minute expiry, and deliver it via email within 30 seconds.
**Validates: Requirements 1.1, 1.2, 7.4**

**Property 2: OTP Validation**
*For any* OTP, if it is valid and not expired, authentication should succeed and issue a JWT token; if invalid or expired, authentication should fail with an error message.
**Validates: Requirements 1.3, 1.4**

**Property 3: Session Management**
*For any* successful authentication, the system should store the JWT token securely and maintain the session until token expiration, at which point re-authentication is required.
**Validates: Requirements 1.5, 1.6**

**Property 4: Password Hashing**
*For any* password stored in the system, it should be hashed using a secure algorithm and never stored in plaintext.
**Validates: Requirements 2.5**

**Property 5: Role-Based Authorization**
*For any* protected resource and user role, access should be granted only if the JWT token is valid and contains the required role permissions; otherwise, access should be denied with an authorization error.
**Validates: Requirements 2.1, 2.2, 2.3, 2.4**

**Property 6: Rate Limiting**
*For any* API endpoint, when requests from a single user exceed 100 per minute, subsequent requests should be rejected until the rate limit window resets.
**Validates: Requirements 3.1**

**Property 7: Input Sanitization**
*For any* user input containing potentially malicious content (XSS payloads), the system should sanitize the input before processing or storage.
**Validates: Requirements 3.2**

**Property 8: CSRF Protection**
*For any* state-changing API request, the system should validate the CSRF token and reject requests with invalid or missing tokens.
**Validates: Requirements 3.3**

### Complaint Submission Properties

**Property 9: EXIF Metadata Extraction**
*For any* photo captured or uploaded, the system should extract EXIF metadata including timestamp, GPS coordinates (if available), and camera information.
**Validates: Requirements 4.3, 10.2**

**Property 10: GPS Requirement Enforcement**
*For any* complaint submission attempt, if GPS is unavailable or disabled, the system should prevent submission and display an error message.
**Validates: Requirements 4.4**

**Property 11: Complaint Creation with Required Fields**
*For any* valid complaint submission with all required fields (title, description, category, photo, GPS coordinates), the system should create a complaint record containing all provided data plus extracted EXIF metadata.
**Validates: Requirements 4.5, 4.6**

**Property 12: Category Selection Validation**
*For any* complaint submission, exactly one category must be selected from the predefined list, otherwise submission should be rejected.
**Validates: Requirements 5.2**

**Property 13: Unique Tracking ID Generation**
*For any* two complaints, their tracking IDs should be unique and never collide.
**Validates: Requirements 6.1**

**Property 14: Tracking ID Communication**
*For any* successfully submitted complaint, the tracking ID should be displayed to the citizen and sent via confirmation email.
**Validates: Requirements 6.2**

**Property 15: Real-Time Status Updates**
*For any* complaint status change, the update should be broadcast to all connected clients within 1 second using Supabase Realtime.
**Validates: Requirements 6.3, 24.2, 24.3, 24.4, 30.3**

**Property 16: Status Change Email Notifications**
*For any* complaint status change, an email notification should be sent to the citizen describing the new status.
**Validates: Requirements 6.4, 7.2**

**Property 17: Completion Email Content**
*For any* completed complaint, the completion email should include resolution photos and the number of reward points earned.
**Validates: Requirements 7.3**

### Engineer Workflow Properties

**Property 18: Verification Queue Display**
*For any* engineer login, the system should display all complaints assigned to that engineer with complete details (location, category, description, photo).
**Validates: Requirements 8.1, 8.2**

**Property 19: Status Transition on Acceptance**
*For any* complaint accepted by an engineer, the status should change to "In Progress" and the map marker should update to yellow in real-time.
**Validates: Requirements 8.3, 8.4**

**Property 20: Work Order Creation with SLA**
*For any* complaint assigned to an engineer, a work order should be created with an SLA timeline calculated based on category and urgency level.
**Validates: Requirements 9.1**

**Property 21: SLA Monitoring**
*For any* work order, when the SLA timeline is exceeded, the complaint should be flagged as overdue and an administrator notification should be sent.
**Validates: Requirements 9.3**

**Property 22: GPS Validation for Resolution Photos**
*For any* resolution photo uploaded by an engineer, if the GPS coordinates differ significantly (>100 meters) from the original complaint location, the complaint should be flagged for fraud review.
**Validates: Requirements 10.1, 10.3**

**Property 23: EXIF Fraud Detection**
*For any* resolution photo, if EXIF metadata indicates photo manipulation (missing timestamp, inconsistent data, software editing markers), the complaint should be flagged for fraud review.
**Validates: Requirements 10.4**

**Property 24: Safety Checklist Enforcement**
*For any* completion attempt, if the safety checklist is incomplete, the system should prevent submission; if complete, submission should be allowed.
**Validates: Requirements 11.1, 11.2, 11.3**

**Property 25: Real-Time Messaging**
*For any* message sent between engineer and administrator within a work order, the recipient should receive a real-time notification.
**Validates: Requirements 12.2, 12.3**

### Administrator Dashboard Properties

**Property 26: Dashboard Statistics Accuracy**
*For any* point in time, the dashboard statistics (total, pending, in-progress, completed complaints) should accurately reflect the current database state and update in real-time when data changes.
**Validates: Requirements 13.1, 13.2**

**Property 27: Statistical Breakdowns**
*For any* dashboard view, statistics should include breakdowns by category, urgency, geographic area, average resolution time, and SLA compliance rate.
**Validates: Requirements 13.3, 13.4**

**Property 28: Live Complaints Table Updates**
*For any* new complaint or status change, the complaints table should update in real-time without requiring manual refresh.
**Validates: Requirements 14.1, 14.2, 14.3**

**Property 29: Map Marker Status Colors**
*For any* complaint on the map, the marker color should be red for Pending, yellow for In Progress, and green for Completed, updating in real-time when status changes.
**Validates: Requirements 15.3, 15.4, 15.5, 15.6, 15.7**

**Property 30: Heatmap Calculation**
*For any* set of complaints, the heatmap should display intensity based only on active complaints (Pending and In Progress statuses) and update in real-time when complaint data changes.
**Validates: Requirements 16.2, 16.3**

**Property 31: Map Filter Application**
*For any* combination of category, status, and urgency filters, only markers matching all selected criteria should be displayed, updating without page refresh.
**Validates: Requirements 17.1, 17.2, 17.3, 17.4**

**Property 32: Engineer Assignment Workflow**
*For any* pending complaint assigned to an engineer, the complaint status should change to "Assigned" and the complaint should appear in the engineer's verification queue.
**Validates: Requirements 18.2, 18.4**

**Property 33: Urgency-Based SLA Adjustment**
*For any* complaint with urgency set to Critical, the SLA timeline should be reduced by 50% compared to the default timeline for that category.
**Validates: Requirements 19.3**

**Property 34: Complaint Sorting by Urgency**
*For any* complaint list display, complaints should be sorted by urgency level in descending order (Critical, High, Medium, Low).
**Validates: Requirements 19.4**

**Property 35: Completion Approval Workflow**
*For any* complaint marked complete by an engineer, the status should change to "Pending Approval"; when approved by admin, status should change to "Completed" and map marker to green; when rejected, it should return to engineer with notes.
**Validates: Requirements 20.1, 20.3, 20.4**

**Property 36: Resolution Proof Storage**
*For any* approved complaint, resolution photos should be uploaded to Supabase Storage with appropriate access controls.
**Validates: Requirements 20.5**

### Reward System Properties

**Property 37: Reward Points Crediting**
*For any* complaint approved by an administrator, exactly 10 reward points should be credited to the citizen's account and the total balance should be updated.
**Validates: Requirements 21.1, 21.2**

**Property 38: Voucher Redemption Eligibility**
*For any* citizen account, voucher redemption should be enabled if and only if the available points balance is at least 20.
**Validates: Requirements 22.1**

**Property 39: Points Deduction on Redemption**
*For any* voucher redemption, exactly 20 points should be deducted from the citizen's available balance.
**Validates: Requirements 22.2**

**Property 40: Voucher Generation**
*For any* voucher redemption, the system should generate a unique voucher code, QR code, and PDF document, then send the PDF via email.
**Validates: Requirements 22.3, 22.4, 22.6**

### Privacy and Data Management Properties

**Property 41: Citizen Data Anonymization**
*For any* administrator view of complaint details or reports, only anonymized citizen IDs should be displayed, never email addresses, phone numbers, or other PII.
**Validates: Requirements 23.1, 23.2, 23.3**

**Property 42: Image Storage with Access Controls**
*For any* image upload (complaint photo or resolution photo), the system should store it in a dedicated bucket with appropriate access controls and generate a unique filename to prevent collisions.
**Validates: Requirements 25.2, 25.3, 25.4**

**Property 43: Signed URL Generation**
*For any* image retrieval request, the system should generate a signed URL with an expiration time for secure access.
**Validates: Requirements 25.5**

**Property 44: Referential Integrity**
*For any* database relationship (e.g., complaint to citizen, work order to complaint), foreign key constraints should maintain referential integrity and prevent orphaned records.
**Validates: Requirements 26.3**

**Property 45: UTC Timestamp Storage**
*For any* timestamp stored in the database, it should be in UTC timezone to ensure consistency across geographic regions.
**Validates: Requirements 26.4**

### API and Integration Properties

**Property 46: REST Compliance**
*For any* API endpoint, HTTP methods and status codes should follow REST conventions (GET for retrieval, POST for creation, PATCH for updates, DELETE for removal, appropriate 2xx/4xx/5xx codes).
**Validates: Requirements 27.2**

**Property 47: Structured Error Responses**
*For any* API error, the response should include a structured error object with error code, message, and relevant details.
**Validates: Requirements 27.3**

**Property 48: Input Validation**
*For any* API request, all input parameters should be validated against expected types, formats, and constraints before processing.
**Validates: Requirements 27.5**

### Performance Properties

**Property 49: Map Rendering Performance**
*For any* map load with up to 10,000 markers, the initial render should complete within 3 seconds.
**Validates: Requirements 30.1**

**Property 50: Complaint Submission Performance**
*For any* complaint submission, the system should process and store the complaint within 2 seconds.
**Validates: Requirements 30.2**

**Property 51: Voucher Generation Performance**
*For any* voucher redemption, the PDF should be generated and delivered via email within 5 seconds.
**Validates: Requirements 30.4**


## Error Handling

### Error Categories

**1. Authentication Errors**
- Invalid credentials (401 Unauthorized)
- Expired JWT token (401 Unauthorized)
- Invalid or expired OTP (400 Bad Request)
- Missing authentication token (401 Unauthorized)
- Insufficient permissions (403 Forbidden)

**2. Validation Errors**
- Missing required fields (400 Bad Request)
- Invalid data format (400 Bad Request)
- Invalid GPS coordinates (400 Bad Request)
- Invalid category or status value (400 Bad Request)
- File size exceeds limit (413 Payload Too Large)
- Unsupported file format (415 Unsupported Media Type)

**3. Business Logic Errors**
- GPS unavailable during complaint submission (400 Bad Request)
- Incomplete safety checklist (400 Bad Request)
- Insufficient reward points for redemption (400 Bad Request)
- Complaint not in correct status for operation (409 Conflict)
- Engineer already assigned to complaint (409 Conflict)

**4. Resource Errors**
- Complaint not found (404 Not Found)
- User not found (404 Not Found)
- Work order not found (404 Not Found)
- Voucher not found (404 Not Found)

**5. External Service Errors**
- Email delivery failure (502 Bad Gateway)
- Storage upload failure (502 Bad Gateway)
- Database connection failure (503 Service Unavailable)
- Real-time subscription failure (503 Service Unavailable)

**6. Rate Limiting Errors**
- Too many requests (429 Too Many Requests)

**7. Server Errors**
- Unexpected server error (500 Internal Server Error)
- Database query error (500 Internal Server Error)
- EXIF extraction failure (500 Internal Server Error)

### Error Response Format

All API errors follow a consistent structure:

```typescript
interface ErrorResponse {
  error: {
    code: string;           // Machine-readable error code
    message: string;        // Human-readable error message
    details?: any;          // Additional error context
    timestamp: string;      // ISO 8601 timestamp
    requestId: string;      // Unique request identifier for debugging
  };
}
```

### Error Handling Strategies

**Frontend Error Handling**
- Display user-friendly error messages in UI
- Log errors to console for debugging
- Retry failed requests with exponential backoff for transient errors
- Redirect to login page on authentication errors
- Show toast notifications for non-critical errors
- Display error boundaries for React component errors

**Backend Error Handling**
- Catch and log all errors with stack traces
- Return structured error responses
- Implement circuit breakers for external service calls
- Retry failed email deliveries up to 3 times
- Gracefully handle database connection failures
- Validate all inputs before processing

**Real-Time Error Handling**
- Automatically reconnect on WebSocket disconnection
- Queue updates during connection loss and replay on reconnection
- Display connection status indicator in UI
- Fallback to polling if WebSocket connection fails repeatedly

**Image Processing Error Handling**
- Validate file format and size before upload
- Handle EXIF extraction failures gracefully (log warning, continue without EXIF)
- Retry failed uploads with exponential backoff
- Provide clear feedback on upload progress and errors

**Email Delivery Error Handling**
- Queue failed emails for retry
- Retry up to 3 times with exponential backoff
- Log failed deliveries for manual investigation
- Provide alternative notification methods if email consistently fails


## Testing Strategy

### Dual Testing Approach

The Aapno Rasto platform requires comprehensive testing using both unit tests and property-based tests. These approaches are complementary and together provide thorough coverage:

- **Unit Tests**: Verify specific examples, edge cases, error conditions, and integration points
- **Property-Based Tests**: Verify universal properties across all inputs through randomized testing

### Property-Based Testing Configuration

**Library Selection**: 
- **JavaScript/TypeScript**: Use `fast-check` library for property-based testing
- All property tests must run minimum 100 iterations due to randomization
- Each property test must reference its design document property using a comment tag

**Tag Format**:
```typescript
// Feature: aapno-rasto, Property 1: OTP Generation and Delivery
```

**Example Property Test**:
```typescript
import fc from 'fast-check';

// Feature: aapno-rasto, Property 13: Unique Tracking ID Generation
test('tracking IDs are always unique', () => {
  fc.assert(
    fc.property(
      fc.array(fc.record({
        title: fc.string(),
        description: fc.string(),
        category: fc.constantFrom('Garbage', 'Street Light', 'Road', 'Water', 'Drainage', 'Public Safety', 'Stray Dog'),
      }), { minLength: 2, maxLength: 100 }),
      (complaints) => {
        const trackingIds = complaints.map(c => generateTrackingId(c));
        const uniqueIds = new Set(trackingIds);
        return trackingIds.length === uniqueIds.size;
      }
    ),
    { numRuns: 100 }
  );
});
```

### Testing Layers

#### 1. Unit Testing

**Authentication Module**
- Test OTP generation with valid email
- Test OTP expiry after 10 minutes
- Test JWT token generation with role information
- Test password hashing and verification
- Test session management
- Edge cases: expired tokens, invalid credentials, malformed emails

**Complaint Module**
- Test complaint creation with all required fields
- Test tracking ID generation
- Test category validation
- Test GPS coordinate validation
- Test EXIF metadata extraction
- Edge cases: missing GPS, invalid coordinates, corrupted images

**Engineer Module**
- Test work order creation
- Test SLA timeline calculation
- Test safety checklist validation
- Test resolution photo upload
- Test fraud detection logic
- Edge cases: overdue SLA, incomplete checklist, GPS mismatch

**Admin Module**
- Test engineer assignment
- Test urgency setting and SLA adjustment
- Test completion approval workflow
- Test rejection workflow
- Edge cases: assigning to unavailable engineer, approving without photos

**Reward Module**
- Test points crediting on approval
- Test voucher generation
- Test points deduction on redemption
- Test PDF and QR code generation
- Edge cases: insufficient points, duplicate redemption

**Real-Time Module**
- Test Supabase Realtime subscription setup
- Test broadcast on complaint creation
- Test broadcast on status change
- Test reconnection logic
- Edge cases: connection loss, subscription failure

#### 2. Property-Based Testing

**Authentication Properties** (Properties 1-8)
- Generate random email addresses and verify OTP delivery
- Generate random passwords and verify hashing
- Generate random JWT tokens and verify validation
- Generate random API requests and verify rate limiting
- Generate malicious inputs and verify sanitization

**Complaint Properties** (Properties 9-17)
- Generate random complaints and verify creation
- Generate random photos and verify EXIF extraction
- Generate random status changes and verify real-time updates
- Generate random tracking IDs and verify uniqueness

**Engineer Properties** (Properties 18-25)
- Generate random work orders and verify SLA calculation
- Generate random resolution photos and verify GPS validation
- Generate random EXIF data and verify fraud detection
- Generate random safety checklists and verify enforcement

**Admin Properties** (Properties 26-36)
- Generate random complaint sets and verify dashboard statistics
- Generate random filter combinations and verify map filtering
- Generate random assignments and verify workflow
- Generate random urgency levels and verify SLA adjustment

**Reward Properties** (Properties 37-40)
- Generate random approvals and verify points crediting
- Generate random redemptions and verify voucher generation
- Generate random balances and verify eligibility

**Privacy Properties** (Properties 41-43)
- Generate random admin views and verify anonymization
- Generate random image uploads and verify access controls

**Data Properties** (Properties 44-45)
- Generate random database operations and verify referential integrity
- Generate random timestamps and verify UTC storage

**API Properties** (Properties 46-48)
- Generate random API requests and verify REST compliance
- Generate random errors and verify structured responses
- Generate random inputs and verify validation

**Performance Properties** (Properties 49-51)
- Generate random complaint sets and verify map rendering time
- Generate random submissions and verify processing time
- Generate random redemptions and verify voucher generation time

#### 3. Integration Testing

**End-to-End Workflows**
- Citizen registration → complaint submission → tracking
- Engineer login → work order acceptance → resolution → completion
- Admin assignment → engineer work → admin approval → reward crediting
- Reward accumulation → voucher redemption → email delivery

**Real-Time Integration**
- Verify real-time updates across multiple connected clients
- Test concurrent complaint submissions
- Test simultaneous status changes
- Test real-time map marker updates

**External Service Integration**
- Test email delivery via Nodemailer
- Test image storage via Supabase Storage
- Test database operations via Supabase PostgreSQL
- Test real-time subscriptions via Supabase Realtime

#### 4. Security Testing

**Authentication Security**
- Test JWT token expiration
- Test password strength requirements
- Test OTP expiry enforcement
- Test session hijacking prevention

**Authorization Security**
- Test role-based access control
- Test unauthorized resource access attempts
- Test privilege escalation attempts

**Input Security**
- Test XSS attack prevention
- Test SQL injection prevention
- Test CSRF token validation
- Test file upload security

**Rate Limiting**
- Test API rate limiting enforcement
- Test rate limit bypass attempts

#### 5. Performance Testing

**Load Testing**
- Test system with 1,000 concurrent users
- Test map rendering with 10,000 markers
- Test real-time updates with 100 simultaneous changes
- Test database query performance under load

**Stress Testing**
- Test system behavior at 2x expected load
- Test recovery after resource exhaustion
- Test graceful degradation

**Scalability Testing**
- Test horizontal scaling of API servers
- Test database connection pooling
- Test CDN performance for static assets

### Test Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage
- **Property Test Coverage**: All 51 correctness properties implemented
- **Integration Test Coverage**: All critical user workflows
- **Security Test Coverage**: All OWASP Top 10 vulnerabilities
- **Performance Test Coverage**: All performance requirements validated

### Continuous Integration

**Automated Testing Pipeline**
1. Run unit tests on every commit
2. Run property tests on every pull request
3. Run integration tests on staging deployment
4. Run security scans on every build
5. Run performance tests weekly

**Test Reporting**
- Generate coverage reports
- Track property test failure rates
- Monitor test execution time
- Alert on test failures

### Testing Tools

- **Unit Testing**: Jest, React Testing Library
- **Property-Based Testing**: fast-check
- **Integration Testing**: Playwright or Cypress
- **API Testing**: Supertest
- **Performance Testing**: k6 or Artillery
- **Security Testing**: OWASP ZAP, npm audit
- **Code Coverage**: Istanbul/nyc

