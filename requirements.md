# Requirements Document: Aapno Rasto (આપણો રસ્તો)

## Introduction

Aapno Rasto is an enterprise-grade, real-time civic complaint management platform designed for the Government of Gujarat. The system enables citizens to report civic issues using live camera capture and GPS location, allows engineers to verify and resolve complaints in the field, and provides administrators with comprehensive monitoring, assignment, and approval capabilities through a real-time map interface. The platform incorporates a reward system to incentivize civic participation and includes robust security, fraud detection, and real-time communication features.

## Problem Statement

Municipal corporations in Gujarat face challenges in efficiently managing civic complaints due to:
- Lack of real-time visibility into complaint status and location
- Fraudulent complaints with manipulated photos or incorrect locations
- Poor citizen engagement and follow-through
- Inefficient assignment and tracking of field engineers
- Limited accountability in complaint resolution
- No incentive mechanism for active civic participation

Aapno Rasto addresses these challenges through real-time tracking, GPS validation, EXIF metadata verification, role-based workflows, and a reward system that encourages citizen engagement.

## User Personas

### Citizen (Complainant)
- Gujarat residents who want to report civic issues
- Need simple, mobile-friendly interface
- Want transparency in complaint status
- Motivated by reward points for resolved complaints
- Expect timely updates via email

### Field Engineer
- Municipal engineers responsible for verifying and resolving complaints
- Work in the field with mobile devices
- Need clear work orders with location and details
- Must document resolution with photos and GPS
- Follow safety protocols and SLA timelines

### Administrator
- Municipal officials managing the complaint system
- Monitor all complaints on real-time map
- Assign engineers based on location and workload
- Approve completed work and credit rewards
- Generate reports and analytics
- Ensure data privacy and system integrity

## Glossary

- **Aapno_Rasto_System**: The complete civic complaint management platform
- **Citizen**: A registered user who can submit and track civic complaints
- **Engineer**: A field worker who verifies and resolves assigned complaints
- **Administrator**: A municipal official with full system access and management capabilities
- **Complaint**: A civic issue report containing title, description, category, photo, GPS coordinates, and metadata
- **Tracking_ID**: A unique identifier assigned to each complaint for status tracking
- **Reward_Points**: Credits earned by citizens for successfully resolved complaints
- **Voucher**: A redeemable certificate generated from accumulated reward points
- **EXIF_Metadata**: Embedded image data including timestamp, GPS coordinates, and camera information
- **SLA_Timeline**: Service Level Agreement deadline for complaint resolution
- **Work_Order**: An assigned complaint task for an engineer to resolve
- **Verification_Queue**: List of pending complaints awaiting engineer verification
- **Safety_Checklist**: Mandatory safety protocol confirmation before marking complaint as complete
- **Real_Time_Map**: Interactive Leaflet-based map showing complaint locations and status
- **Heatmap**: Visual representation of complaint density across geographic areas
- **Supabase_Realtime**: Real-time database subscription system for live updates
- **JWT_Token**: JSON Web Token used for secure authentication and authorization
- **OTP**: One-Time Password sent via email for user verification
- **Rate_Limiting**: Security mechanism to prevent API abuse
- **XSS**: Cross-Site Scripting attack prevention
- **CSRF**: Cross-Site Request Forgery attack prevention
- **Anonymized_Citizen_ID**: De-identified user reference visible to administrators

## Requirements

### Requirement 1: Citizen Registration and Authentication

**User Story:** As a citizen, I want to register using my Gmail account with OTP verification, so that I can securely access the platform and submit complaints.

#### Acceptance Criteria

1. WHEN a citizen provides a Gmail address, THE Aapno_Rasto_System SHALL send a 6-digit OTP to that email address
2. WHEN an OTP is generated, THE Aapno_Rasto_System SHALL set an expiry time of 10 minutes
3. WHEN a citizen enters a valid OTP within the expiry time, THE Aapno_Rasto_System SHALL create a user account and issue a JWT_Token
4. WHEN a citizen enters an invalid or expired OTP, THE Aapno_Rasto_System SHALL reject the authentication attempt and display an error message
5. WHEN a citizen successfully authenticates, THE Aapno_Rasto_System SHALL store the JWT_Token securely and maintain the session
6. WHEN a JWT_Token expires, THE Aapno_Rasto_System SHALL require re-authentication

### Requirement 2: Role-Based Authentication

**User Story:** As an engineer or administrator, I want to log in with role-based credentials, so that I can access features specific to my role.

#### Acceptance Criteria

1. WHEN an engineer or administrator provides credentials, THE Aapno_Rasto_System SHALL verify the username and password against stored hashed values
2. WHEN credentials are valid, THE Aapno_Rasto_System SHALL issue a JWT_Token containing role information
3. WHEN a user attempts to access a protected resource, THE Aapno_Rasto_System SHALL validate the JWT_Token and verify role permissions
4. WHEN a user lacks required permissions, THE Aapno_Rasto_System SHALL deny access and return an authorization error
5. THE Aapno_Rasto_System SHALL hash all passwords using a secure hashing algorithm before storage

### Requirement 3: Security Protections

**User Story:** As a system administrator, I want comprehensive security protections, so that the platform is protected from common web vulnerabilities and abuse.

#### Acceptance Criteria

1. WHEN API requests exceed defined thresholds, THE Aapno_Rasto_System SHALL implement rate limiting to prevent abuse
2. WHEN processing user input, THE Aapno_Rasto_System SHALL sanitize all inputs to prevent XSS attacks
3. WHEN handling state-changing requests, THE Aapno_Rasto_System SHALL validate CSRF tokens
4. WHEN storing sensitive data, THE Aapno_Rasto_System SHALL encrypt data at rest
5. WHEN transmitting data, THE Aapno_Rasto_System SHALL use HTTPS for all communications

### Requirement 4: Complaint Submission with Live Camera

**User Story:** As a citizen, I want to submit complaints using live camera capture only, so that the system can verify authenticity through real-time photo capture.

#### Acceptance Criteria

1. WHEN a citizen initiates complaint submission, THE Aapno_Rasto_System SHALL activate the device camera for live capture
2. THE Aapno_Rasto_System SHALL prevent gallery photo uploads during complaint submission
3. WHEN a photo is captured, THE Aapno_Rasto_System SHALL extract EXIF_Metadata including timestamp, GPS coordinates, and camera information
4. WHEN GPS is unavailable or disabled, THE Aapno_Rasto_System SHALL prevent complaint submission and display an error message
5. WHEN a complaint is submitted, THE Aapno_Rasto_System SHALL automatically capture the device's current GPS coordinates
6. WHEN all required fields are provided, THE Aapno_Rasto_System SHALL create a complaint record with title, description, category, photo, latitude, longitude, and EXIF_Metadata

### Requirement 5: Complaint Categories

**User Story:** As a citizen, I want to categorize my complaint, so that it can be routed to the appropriate department.

#### Acceptance Criteria

1. THE Aapno_Rasto_System SHALL provide the following complaint categories: Garbage, Street Light, Road, Water, Drainage, Public Safety, Stray Dog
2. WHEN submitting a complaint, THE Aapno_Rasto_System SHALL require the citizen to select exactly one category
3. WHEN a category is selected, THE Aapno_Rasto_System SHALL store it with the complaint record

### Requirement 6: Complaint Tracking

**User Story:** As a citizen, I want to receive a tracking ID and real-time status updates, so that I can monitor the progress of my complaint.

#### Acceptance Criteria

1. WHEN a complaint is successfully submitted, THE Aapno_Rasto_System SHALL generate a unique Tracking_ID
2. WHEN a Tracking_ID is generated, THE Aapno_Rasto_System SHALL display it to the citizen and send a confirmation email
3. WHEN a complaint status changes, THE Aapno_Rasto_System SHALL update the status in real-time using Supabase_Realtime
4. WHEN a complaint status changes, THE Aapno_Rasto_System SHALL send an email notification to the citizen
5. THE Aapno_Rasto_System SHALL support the following complaint statuses: Pending, Assigned, In Progress, Completed, Rejected

### Requirement 7: Email Notifications

**User Story:** As a citizen, I want to receive email notifications at key stages, so that I stay informed about my complaint without manually checking.

#### Acceptance Criteria

1. WHEN a complaint is submitted, THE Aapno_Rasto_System SHALL send a confirmation email with the Tracking_ID
2. WHEN an engineer is assigned to a complaint, THE Aapno_Rasto_System SHALL send an assignment notification email to the citizen
3. WHEN a complaint is marked as completed, THE Aapno_Rasto_System SHALL send a completion email with resolution photos and earned Reward_Points
4. WHEN an OTP is requested, THE Aapno_Rasto_System SHALL send the OTP via email within 30 seconds

### Requirement 8: Engineer Verification Queue

**User Story:** As an engineer, I want to view a verification queue of pending complaints, so that I can prioritize and accept work orders.

#### Acceptance Criteria

1. WHEN an engineer logs in, THE Aapno_Rasto_System SHALL display a Verification_Queue of complaints assigned to that engineer
2. WHEN displaying the Verification_Queue, THE Aapno_Rasto_System SHALL show complaint details including location, category, description, and photo
3. WHEN an engineer accepts a complaint, THE Aapno_Rasto_System SHALL change the complaint status to In Progress
4. WHEN a complaint status changes to In Progress, THE Aapno_Rasto_System SHALL update the Real_Time_Map marker color to yellow

### Requirement 9: Work Order Management

**User Story:** As an engineer, I want to manage work orders with SLA timelines, so that I can complete tasks within required deadlines.

#### Acceptance Criteria

1. WHEN a complaint is assigned to an engineer, THE Aapno_Rasto_System SHALL create a Work_Order with an SLA_Timeline
2. WHEN displaying a Work_Order, THE Aapno_Rasto_System SHALL show the remaining time until SLA_Timeline expiration
3. WHEN an SLA_Timeline is exceeded, THE Aapno_Rasto_System SHALL flag the complaint as overdue and notify the administrator
4. WHEN an engineer views a Work_Order, THE Aapno_Rasto_System SHALL display the complaint location on a map with navigation support

### Requirement 10: Field Photo Updates with GPS Validation

**User Story:** As an engineer, I want to upload resolution photos with GPS validation, so that I can document completed work with location verification.

#### Acceptance Criteria

1. WHEN an engineer uploads a resolution photo, THE Aapno_Rasto_System SHALL capture the current GPS coordinates
2. WHEN a resolution photo is uploaded, THE Aapno_Rasto_System SHALL extract EXIF_Metadata
3. WHEN GPS coordinates from the resolution photo differ significantly from the original complaint location, THE Aapno_Rasto_System SHALL flag the complaint for fraud detection review
4. WHEN EXIF_Metadata indicates photo manipulation or timestamp inconsistency, THE Aapno_Rasto_System SHALL flag the complaint for fraud detection review

### Requirement 11: Safety Checklist

**User Story:** As an engineer, I want to complete a mandatory safety checklist before marking work as complete, so that safety protocols are followed.

#### Acceptance Criteria

1. WHEN an engineer attempts to mark a complaint as complete, THE Aapno_Rasto_System SHALL require completion of a Safety_Checklist
2. WHEN the Safety_Checklist is incomplete, THE Aapno_Rasto_System SHALL prevent the engineer from submitting the completion request
3. WHEN the Safety_Checklist is complete, THE Aapno_Rasto_System SHALL allow the engineer to submit the complaint for administrator approval

### Requirement 12: Engineer-Admin Communication

**User Story:** As an engineer, I want structured communication with administrators, so that I can request guidance or report issues during complaint resolution.

#### Acceptance Criteria

1. WHEN an engineer needs to communicate with an administrator, THE Aapno_Rasto_System SHALL provide a messaging interface within the Work_Order
2. WHEN an engineer sends a message, THE Aapno_Rasto_System SHALL notify the administrator in real-time
3. WHEN an administrator responds, THE Aapno_Rasto_System SHALL notify the engineer in real-time

### Requirement 13: Administrator Dashboard

**User Story:** As an administrator, I want a live dashboard with statistics, so that I can monitor system performance and complaint metrics.

#### Acceptance Criteria

1. WHEN an administrator accesses the dashboard, THE Aapno_Rasto_System SHALL display real-time statistics including total complaints, pending complaints, in-progress complaints, and completed complaints
2. WHEN complaint data changes, THE Aapno_Rasto_System SHALL update dashboard statistics in real-time using Supabase_Realtime
3. WHEN displaying statistics, THE Aapno_Rasto_System SHALL provide breakdowns by category, urgency, and geographic area
4. WHEN an administrator views the dashboard, THE Aapno_Rasto_System SHALL display average resolution time and SLA compliance metrics

### Requirement 14: Live Complaints Table

**User Story:** As an administrator, I want to view all complaints in a live table, so that I can quickly access and manage complaint details.

#### Acceptance Criteria

1. WHEN an administrator accesses the complaints table, THE Aapno_Rasto_System SHALL display all complaints with key details including Tracking_ID, category, status, location, and assigned engineer
2. WHEN a new complaint is created, THE Aapno_Rasto_System SHALL add it to the table in real-time
3. WHEN a complaint status changes, THE Aapno_Rasto_System SHALL update the table row in real-time
4. WHEN an administrator clicks on a complaint row, THE Aapno_Rasto_System SHALL display full complaint details including photos and EXIF_Metadata

### Requirement 15: Real-Time Map with Leaflet

**User Story:** As an administrator, I want a Leaflet-based real-time map showing all complaints, so that I can visualize complaint distribution and status geographically.

#### Acceptance Criteria

1. THE Aapno_Rasto_System SHALL use Leaflet.js for map rendering
2. WHEN displaying the Real_Time_Map, THE Aapno_Rasto_System SHALL restrict the map boundary to Gujarat state
3. WHEN a complaint is created, THE Aapno_Rasto_System SHALL add a marker to the Real_Time_Map at the complaint's GPS coordinates
4. WHEN a complaint status is Pending, THE Aapno_Rasto_System SHALL display a red marker
5. WHEN a complaint status is In Progress, THE Aapno_Rasto_System SHALL display a yellow marker
6. WHEN a complaint status is Completed, THE Aapno_Rasto_System SHALL display a green marker
7. WHEN a complaint status changes, THE Aapno_Rasto_System SHALL update the marker color in real-time
8. WHEN an administrator clicks on a marker, THE Aapno_Rasto_System SHALL display complaint details in a popup

### Requirement 16: Heatmap Visualization

**User Story:** As an administrator, I want to view a heatmap of active complaints, so that I can identify areas with high complaint density.

#### Acceptance Criteria

1. WHEN an administrator enables heatmap view, THE Aapno_Rasto_System SHALL display a Heatmap overlay on the Real_Time_Map
2. WHEN calculating heatmap intensity, THE Aapno_Rasto_System SHALL consider only active complaints (Pending and In Progress statuses)
3. WHEN complaint data changes, THE Aapno_Rasto_System SHALL update the Heatmap in real-time

### Requirement 17: Map Filters

**User Story:** As an administrator, I want to filter map markers by category, status, and urgency, so that I can focus on specific complaint types.

#### Acceptance Criteria

1. WHEN an administrator applies a category filter, THE Aapno_Rasto_System SHALL display only markers matching the selected categories
2. WHEN an administrator applies a status filter, THE Aapno_Rasto_System SHALL display only markers matching the selected statuses
3. WHEN an administrator applies an urgency filter, THE Aapno_Rasto_System SHALL display only markers matching the selected urgency levels
4. WHEN filters are applied, THE Aapno_Rasto_System SHALL update the map display without requiring a page refresh

### Requirement 18: Engineer Assignment

**User Story:** As an administrator, I want to assign complaints to engineers, so that work is distributed efficiently.

#### Acceptance Criteria

1. WHEN an administrator selects a pending complaint, THE Aapno_Rasto_System SHALL display a list of available engineers
2. WHEN an administrator assigns an engineer to a complaint, THE Aapno_Rasto_System SHALL update the complaint status to Assigned
3. WHEN an engineer is assigned, THE Aapno_Rasto_System SHALL send an email notification to the citizen
4. WHEN an engineer is assigned, THE Aapno_Rasto_System SHALL add the complaint to the engineer's Verification_Queue

### Requirement 19: Urgency Setting

**User Story:** As an administrator, I want to set complaint urgency levels, so that critical issues are prioritized.

#### Acceptance Criteria

1. THE Aapno_Rasto_System SHALL support the following urgency levels: Low, Medium, High, Critical
2. WHEN an administrator sets a complaint urgency, THE Aapno_Rasto_System SHALL update the complaint record
3. WHEN urgency is set to Critical, THE Aapno_Rasto_System SHALL reduce the SLA_Timeline by 50%
4. WHEN displaying complaints, THE Aapno_Rasto_System SHALL sort by urgency level in descending order

### Requirement 20: Completion Approval

**User Story:** As an administrator, I want to approve completed complaints and upload resolution proofs, so that I can verify work quality before crediting rewards.

#### Acceptance Criteria

1. WHEN an engineer marks a complaint as complete, THE Aapno_Rasto_System SHALL change the status to Pending Approval
2. WHEN an administrator reviews a completed complaint, THE Aapno_Rasto_System SHALL display resolution photos, Safety_Checklist, and EXIF_Metadata
3. WHEN an administrator approves a complaint, THE Aapno_Rasto_System SHALL change the status to Completed and update the Real_Time_Map marker to green
4. WHEN an administrator rejects a complaint, THE Aapno_Rasto_System SHALL return it to the engineer with rejection notes
5. WHEN an administrator approves a complaint, THE Aapno_Rasto_System SHALL upload resolution proofs to Supabase Storage

### Requirement 21: Reward Points System

**User Story:** As a citizen, I want to earn reward points for successfully resolved complaints, so that I am incentivized to participate in civic improvement.

#### Acceptance Criteria

1. WHEN a complaint is approved by an administrator, THE Aapno_Rasto_System SHALL credit 10 Reward_Points to the citizen's account
2. WHEN Reward_Points are credited, THE Aapno_Rasto_System SHALL update the citizen's total points balance
3. WHEN Reward_Points are credited, THE Aapno_Rasto_System SHALL include the points information in the completion email
4. WHEN a citizen views their profile, THE Aapno_Rasto_System SHALL display the current Reward_Points balance

### Requirement 22: Voucher Redemption

**User Story:** As a citizen, I want to redeem reward points for vouchers, so that I can receive tangible benefits for my civic participation.

#### Acceptance Criteria

1. WHEN a citizen has at least 20 Reward_Points, THE Aapno_Rasto_System SHALL enable voucher redemption
2. WHEN a citizen redeems points for a Voucher, THE Aapno_Rasto_System SHALL deduct 20 Reward_Points from their balance
3. WHEN a Voucher is generated, THE Aapno_Rasto_System SHALL create a unique voucher code and QR code
4. WHEN a Voucher is generated, THE Aapno_Rasto_System SHALL create a PDF document containing the voucher details
5. THE Aapno_Rasto_System SHALL support vouchers for the following services: property tax, water bill, electricity bill, RTO services, municipal services
6. WHEN a Voucher is generated, THE Aapno_Rasto_System SHALL send the PDF to the citizen via email

### Requirement 23: Data Privacy for Administrators

**User Story:** As a system architect, I want administrators to see only anonymized citizen IDs, so that personal data privacy is protected.

#### Acceptance Criteria

1. WHEN an administrator views complaint details, THE Aapno_Rasto_System SHALL display an Anonymized_Citizen_ID instead of personal information
2. THE Aapno_Rasto_System SHALL prevent administrators from accessing citizen email addresses, phone numbers, or other personally identifiable information
3. WHEN generating reports, THE Aapno_Rasto_System SHALL use Anonymized_Citizen_ID for all citizen references

### Requirement 24: Real-Time Updates with Supabase

**User Story:** As a user of any role, I want real-time updates without manual refresh, so that I always see current information.

#### Acceptance Criteria

1. THE Aapno_Rasto_System SHALL use Supabase_Realtime for all real-time data synchronization
2. WHEN a complaint is created, THE Aapno_Rasto_System SHALL broadcast the update to all connected clients
3. WHEN a complaint status changes, THE Aapno_Rasto_System SHALL broadcast the update to all connected clients
4. WHEN a complaint is assigned, THE Aapno_Rasto_System SHALL broadcast the update to all connected clients
5. THE Aapno_Rasto_System SHALL establish real-time subscriptions for complaints, assignments, and status changes

### Requirement 25: Image Storage

**User Story:** As a system architect, I want secure and scalable image storage, so that complaint photos and resolution proofs are reliably stored and accessible.

#### Acceptance Criteria

1. THE Aapno_Rasto_System SHALL use Supabase Storage for all image storage
2. WHEN a complaint photo is uploaded, THE Aapno_Rasto_System SHALL store it in a dedicated bucket with appropriate access controls
3. WHEN a resolution photo is uploaded, THE Aapno_Rasto_System SHALL store it in a dedicated bucket with appropriate access controls
4. WHEN storing images, THE Aapno_Rasto_System SHALL generate unique filenames to prevent collisions
5. WHEN retrieving images, THE Aapno_Rasto_System SHALL use signed URLs with expiration times for security

### Requirement 26: Database Schema

**User Story:** As a system architect, I want a well-designed PostgreSQL database schema, so that data is organized efficiently and supports all system requirements.

#### Acceptance Criteria

1. THE Aapno_Rasto_System SHALL use Supabase PostgreSQL for all relational data storage
2. THE Aapno_Rasto_System SHALL define tables for users, complaints, work_orders, reward_points, vouchers, and messages
3. WHEN defining relationships, THE Aapno_Rasto_System SHALL use foreign keys to maintain referential integrity
4. WHEN storing timestamps, THE Aapno_Rasto_System SHALL use UTC timezone
5. THE Aapno_Rasto_System SHALL create appropriate indexes for frequently queried fields

### Requirement 27: API Design

**User Story:** As a frontend developer, I want a well-documented RESTful API, so that I can integrate the frontend with backend services.

#### Acceptance Criteria

1. THE Aapno_Rasto_System SHALL provide RESTful API endpoints for all core operations
2. WHEN designing API endpoints, THE Aapno_Rasto_System SHALL follow REST conventions for HTTP methods and status codes
3. WHEN an API error occurs, THE Aapno_Rasto_System SHALL return structured error responses with error codes and messages
4. THE Aapno_Rasto_System SHALL provide API endpoints for authentication, complaint management, engineer operations, and administrator operations
5. WHEN processing API requests, THE Aapno_Rasto_System SHALL validate all input parameters

### Requirement 28: Frontend Architecture

**User Story:** As a frontend developer, I want a modern React-based architecture, so that the application is maintainable and performant.

#### Acceptance Criteria

1. THE Aapno_Rasto_System SHALL use React 18 with Vite for the frontend application
2. THE Aapno_Rasto_System SHALL use Tailwind CSS for styling
3. THE Aapno_Rasto_System SHALL use React Router for client-side routing
4. THE Aapno_Rasto_System SHALL use Context API for state management
5. THE Aapno_Rasto_System SHALL use Leaflet.js for map rendering

### Requirement 29: Deployment Architecture

**User Story:** As a DevOps engineer, I want a clear deployment architecture, so that the system can be deployed reliably to production.

#### Acceptance Criteria

1. THE Aapno_Rasto_System SHALL deploy the frontend to Netlify
2. THE Aapno_Rasto_System SHALL deploy the backend to Render
3. THE Aapno_Rasto_System SHALL use Supabase for database and storage hosting
4. WHEN deploying, THE Aapno_Rasto_System SHALL use environment variables for configuration
5. WHEN deploying, THE Aapno_Rasto_System SHALL enable HTTPS for all services

### Requirement 30: Performance Requirements

**User Story:** As a system administrator, I want the system to handle expected load efficiently, so that users have a responsive experience.

#### Acceptance Criteria

1. WHEN loading the Real_Time_Map with up to 10,000 markers, THE Aapno_Rasto_System SHALL render the map within 3 seconds
2. WHEN submitting a complaint, THE Aapno_Rasto_System SHALL process and store the complaint within 2 seconds
3. WHEN real-time updates occur, THE Aapno_Rasto_System SHALL propagate changes to connected clients within 1 second
4. WHEN generating a Voucher PDF, THE Aapno_Rasto_System SHALL create and deliver the PDF within 5 seconds

## Constraints

1. The system must use only live camera capture for complaint photos (no gallery uploads)
2. GPS must be enabled and available for complaint submission
3. The map must be restricted to Gujarat state boundaries
4. Google Maps cannot be used (Leaflet.js required)
5. The system must use Supabase for database, storage, and real-time functionality
6. The frontend must be deployed to Netlify
7. The backend must be deployed to Render
8. All passwords must be hashed before storage
9. All communications must use HTTPS
10. Administrators must not have access to citizen personal data (anonymized IDs only)

## Assumptions

1. Citizens have smartphones with camera and GPS capabilities
2. Citizens have valid Gmail accounts for registration
3. Engineers have mobile devices with GPS for field work
4. Internet connectivity is available for real-time updates
5. Supabase service is available and reliable
6. Email delivery service (Nodemailer) is configured and operational
7. Municipal departments have defined SLA timelines for each complaint category
8. Voucher redemption process is integrated with municipal billing systems
9. Engineers are trained on safety protocols and checklist requirements
10. The system will initially serve Gujarat state only

## Non-Functional Requirements

### Security
- All passwords must be hashed using bcrypt or similar secure algorithm
- JWT tokens must expire after 24 hours
- API rate limiting must prevent more than 100 requests per minute per user
- All user inputs must be sanitized to prevent XSS attacks
- CSRF tokens must be validated for state-changing operations
- Image uploads must be scanned for malicious content

### Performance
- Map rendering must support up to 10,000 concurrent markers
- Real-time updates must propagate within 1 second
- API response time must be under 500ms for 95% of requests
- Image uploads must support files up to 10MB
- System must support 1,000 concurrent users

### Reliability
- System uptime must be 99.5% or higher
- Database backups must occur daily
- Failed email deliveries must be retried up to 3 times
- Real-time connections must automatically reconnect on network interruption

### Usability
- Mobile-first responsive design for all user interfaces
- Support for English and Gujarati languages
- Accessible design following WCAG 2.1 Level AA guidelines
- Clear error messages and user feedback

### Scalability
- System must scale horizontally to handle increased load
- Database must support up to 1 million complaints
- Storage must support up to 10TB of images

### Maintainability
- Code must follow established style guides
- All APIs must be documented
- Database schema must be version controlled
- Deployment must be automated via CI/CD pipelines
