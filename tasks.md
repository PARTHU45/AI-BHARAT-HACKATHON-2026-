# Implementation Plan: Aapno Rasto (આપણો રસ્તો)

## Overview

This implementation plan breaks down the Aapno Rasto civic complaint management platform into discrete, incremental coding tasks. The plan follows a bottom-up approach, starting with foundational infrastructure (database, authentication), then building core services (complaints, engineers, admin), and finally implementing the frontend applications. Each task builds on previous work, ensuring no orphaned code and enabling early validation through testing.

The implementation uses:
- **Backend**: Node.js with Express, TypeScript
- **Frontend**: React 18 with Vite, TypeScript, Tailwind CSS
- **Database**: Supabase PostgreSQL with Realtime
- **Storage**: Supabase Storage
- **Testing**: Jest for unit tests, fast-check for property-based tests

## Tasks

- [x] 1. Set up project structure and development environment
  - Create monorepo structure with backend and frontend directories
  - Initialize TypeScript configuration for both projects
  - Set up ESLint and Prettier for code quality
  - Configure environment variables for Supabase, SMTP, and deployment
  - Install core dependencies (Express, React, Vite, Tailwind CSS)
  - Set up testing frameworks (Jest, fast-check, React Testing Library)
  - _Requirements: 28.1, 28.2, 28.3, 28.4, 28.5_

- [ ] 2. Set up Supabase database schema and migrations
  - [x] 2.1 Create database migration files for all tables
    - Create users table with role-based fields and anonymized_id
    - Create otps table with expiry tracking
    - Create complaints table with GPS, EXIF metadata, and status fields
    - Create work_orders table with SLA and safety checklist fields
    - Create resolution_photos table with GPS validation fields
    - Create reward_points table with transaction tracking
    - Create vouchers table with QR code and PDF fields
    - Create messages table for engineer-admin communication
    - Create status_history table for audit trail
    - _Requirements: 26.2, 26.3, 26.4, 26.5_
  
  - [ ]* 2.2 Write property test for referential integrity
    - **Property 44: Referential Integrity**
    - **Validates: Requirements 26.3**
  
  - [ ]* 2.3 Write property test for UTC timestamp storage
    - **Property 45: UTC Timestamp Storage**
    - **Validates: Requirements 26.4**


- [ ] 3. Implement authentication service
  - [x] 3.1 Create user registration with OTP generation
    - Implement Gmail validation
    - Generate 6-digit OTP with 10-minute expiry
    - Store OTP in database with expiry timestamp
    - Send OTP via Nodemailer
    - _Requirements: 1.1, 1.2_
  
  - [x] 3.2 Create OTP verification and JWT token issuance
    - Validate OTP against database
    - Check expiry time
    - Create user account on successful verification
    - Generate JWT token with role information
    - Hash password using bcrypt
    - _Requirements: 1.3, 1.4, 2.5_
  
  - [x] 3.3 Implement role-based login for engineers and admins
    - Verify credentials against hashed passwords
    - Issue JWT token with role claims
    - _Requirements: 2.1, 2.2_
  
  - [ ]* 3.4 Write property test for OTP generation and delivery
    - **Property 1: OTP Generation and Delivery**
    - **Validates: Requirements 1.1, 1.2, 7.4**
  
  - [ ]* 3.5 Write property test for OTP validation
    - **Property 2: OTP Validation**
    - **Validates: Requirements 1.3, 1.4**
  
  - [ ]* 3.6 Write property test for password hashing
    - **Property 4: Password Hashing**
    - **Validates: Requirements 2.5**

- [ ] 4. Implement authentication middleware and security
  - [x] 4.1 Create JWT validation middleware
    - Verify JWT token signature and expiry
    - Extract user and role information
    - Attach to request context
    - _Requirements: 1.6, 2.3_
  
  - [x] 4.2 Create role-based authorization middleware
    - Check user role against required permissions
    - Return 403 for insufficient permissions
    - _Requirements: 2.4_
  
  - [x] 4.3 Implement rate limiting middleware
    - Track requests per user per minute
    - Reject requests exceeding 100/minute threshold
    - _Requirements: 3.1_
  
  - [x] 4.4 Implement input sanitization middleware
    - Sanitize all user inputs to prevent XSS
    - Validate input formats and types
    - _Requirements: 3.2, 27.5_
  
  - [x] 4.5 Implement CSRF protection middleware
    - Generate and validate CSRF tokens
    - Require tokens for state-changing requests
    - _Requirements: 3.3_
  
  - [ ]* 4.6 Write property test for session management
    - **Property 3: Session Management**
    - **Validates: Requirements 1.5, 1.6**
  
  - [ ]* 4.7 Write property test for role-based authorization
    - **Property 5: Role-Based Authorization**
    - **Validates: Requirements 2.1, 2.2, 2.3, 2.4**
  
  - [ ]* 4.8 Write property test for rate limiting
    - **Property 6: Rate Limiting**
    - **Validates: Requirements 3.1**
  
  - [ ]* 4.9 Write property test for input sanitization
    - **Property 7: Input Sanitization**
    - **Validates: Requirements 3.2**
  
  - [ ]* 4.10 Write property test for CSRF protection
    - **Property 8: CSRF Protection**
    - **Validates: Requirements 3.3**

- [x] 5. Checkpoint - Ensure authentication and security tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 6. Implement EXIF metadata extraction and fraud detection
  - [x] 6.1 Create EXIF extraction utility
    - Use exif-parser or similar library
    - Extract timestamp, GPS coordinates, camera make/model, software
    - Handle missing or corrupted EXIF data gracefully
    - _Requirements: 4.3, 10.2_
  
  - [x] 6.2 Create fraud detection service
    - Validate GPS distance between complaint and resolution photos
    - Check for photo manipulation indicators in EXIF
    - Flag complaints exceeding thresholds
    - _Requirements: 10.3, 10.4_
  
  - [ ]* 6.3 Write property test for EXIF metadata extraction
    - **Property 9: EXIF Metadata Extraction**
    - **Validates: Requirements 4.3, 10.2**
  
  - [ ]* 6.4 Write property test for GPS validation
    - **Property 22: GPS Validation for Resolution Photos**
    - **Validates: Requirements 10.1, 10.3**
  
  - [ ]* 6.5 Write property test for EXIF fraud detection
    - **Property 23: EXIF Fraud Detection**
    - **Validates: Requirements 10.4**

- [ ] 7. Implement Supabase Storage integration
  - [x] 7.1 Create image upload service
    - Configure Supabase Storage buckets for complaints and resolutions
    - Generate unique filenames using UUID
    - Upload images with appropriate access controls
    - Return public URLs or signed URLs
    - _Requirements: 25.2, 25.3, 25.4_
  
  - [x] 7.2 Create signed URL generation service
    - Generate time-limited signed URLs for image access
    - Set appropriate expiration times
    - _Requirements: 25.5_
  
  - [ ]* 7.3 Write property test for image storage with access controls
    - **Property 42: Image Storage with Access Controls**
    - **Validates: Requirements 25.2, 25.3, 25.4**
  
  - [ ]* 7.4 Write property test for signed URL generation
    - **Property 43: Signed URL Generation**
    - **Validates: Requirements 25.5**

- [ ] 8. Implement complaint service
  - [x] 8.1 Create complaint submission endpoint
    - Validate all required fields (title, description, category, photo, GPS)
    - Extract EXIF metadata from photo
    - Upload photo to Supabase Storage
    - Generate unique tracking ID
    - Create complaint record in database
    - Send confirmation email with tracking ID
    - Broadcast real-time update
    - _Requirements: 4.1, 4.2, 4.5, 4.6, 5.2, 6.1, 6.2_
  
  - [x] 8.2 Create complaint tracking endpoint
    - Retrieve complaint by tracking ID
    - Include status history
    - Return anonymized data for admin views
    - _Requirements: 6.1, 23.1_
  
  - [x] 8.3 Create complaint listing endpoint
    - Support filtering by status, category, urgency
    - Support pagination
    - Return anonymized citizen IDs for admin
    - _Requirements: 14.1, 23.1_
  
  - [ ]* 8.4 Write property test for GPS requirement enforcement
    - **Property 10: GPS Requirement Enforcement**
    - **Validates: Requirements 4.4**
  
  - [ ]* 8.5 Write property test for complaint creation
    - **Property 11: Complaint Creation with Required Fields**
    - **Validates: Requirements 4.5, 4.6**
  
  - [ ]* 8.6 Write property test for category validation
    - **Property 12: Category Selection Validation**
    - **Validates: Requirements 5.2**
  
  - [ ]* 8.7 Write property test for unique tracking ID generation
    - **Property 13: Unique Tracking ID Generation**
    - **Validates: Requirements 6.1**
  
  - [ ]* 8.8 Write property test for tracking ID communication
    - **Property 14: Tracking ID Communication**
    - **Validates: Requirements 6.2**

- [ ] 9. Implement Supabase Realtime integration
  - [x] 9.1 Create real-time broadcast service
    - Set up Supabase Realtime client
    - Create broadcast functions for complaint creation, status changes, assignments
    - Handle connection errors and reconnection
    - _Requirements: 24.1, 24.2, 24.3, 24.4_
  
  - [x] 9.2 Create real-time subscription utilities
    - Create subscription helpers for frontend
    - Handle automatic reconnection
    - Queue updates during disconnection
    - _Requirements: 24.5_
  
  - [ ]* 9.3 Write property test for real-time status updates
    - **Property 15: Real-Time Status Updates**
    - **Validates: Requirements 6.3, 24.2, 24.3, 24.4, 30.3**

- [ ] 10. Implement email notification service
  - [ ] 10.1 Create email template system
    - Create templates for OTP, confirmation, assignment, completion
    - Support dynamic content injection
    - _Requirements: 7.1, 7.2, 7.3, 7.4_
  
  - [x] 10.2 Create email sending service with retry logic
    - Configure Nodemailer with SMTP settings
    - Implement retry logic (up to 3 attempts)
    - Log failed deliveries
    - _Requirements: 7.1, 7.2, 7.3, 7.4_
  
  - [ ]* 10.3 Write property test for status change email notifications
    - **Property 16: Status Change Email Notifications**
    - **Validates: Requirements 6.4, 7.2**
  
  - [ ]* 10.4 Write property test for completion email content
    - **Property 17: Completion Email Content**
    - **Validates: Requirements 7.3**

- [x] 11. Checkpoint - Ensure complaint and notification services work
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 12. Implement engineer work order service
  - [x] 12.1 Create work order creation logic
    - Generate work order when complaint is assigned
    - Calculate SLA timeline based on category and urgency
    - Store in database
    - _Requirements: 9.1_
  
  - [x] 12.2 Create engineer verification queue endpoint
    - Retrieve all work orders for logged-in engineer
    - Include complaint details (location, category, description, photo)
    - Sort by urgency and SLA deadline
    - _Requirements: 8.1, 8.2_
  
  - [ ] 12.3 Create work order acceptance endpoint
    - Update complaint status to "In Progress"
    - Update work order status
    - Broadcast real-time update
    - Update map marker color
    - _Requirements: 8.3, 8.4_
  
  - [ ] 12.4 Create resolution photo upload endpoint
    - Capture current GPS coordinates
    - Extract EXIF metadata
    - Validate GPS distance from original complaint
    - Check for fraud indicators
    - Upload photo to storage
    - Store resolution photo record
    - _Requirements: 10.1, 10.2, 10.3, 10.4_
  
  - [ ] 12.5 Create safety checklist validation
    - Define safety checklist structure
    - Validate all required items are checked
    - Prevent completion if incomplete
    - _Requirements: 11.1, 11.2, 11.3_
  
  - [ ] 12.6 Create work order completion endpoint
    - Validate safety checklist completion
    - Change complaint status to "Pending Approval"
    - Store completion notes
    - Broadcast real-time update
    - _Requirements: 11.1, 11.2, 11.3, 20.1_
  
  - [ ]* 12.7 Write property test for verification queue display
    - **Property 18: Verification Queue Display**
    - **Validates: Requirements 8.1, 8.2**
  
  - [ ]* 12.8 Write property test for status transition on acceptance
    - **Property 19: Status Transition on Acceptance**
    - **Validates: Requirements 8.3, 8.4**
  
  - [ ]* 12.9 Write property test for work order creation with SLA
    - **Property 20: Work Order Creation with SLA**
    - **Validates: Requirements 9.1**
  
  - [ ]* 12.10 Write property test for SLA monitoring
    - **Property 21: SLA Monitoring**
    - **Validates: Requirements 9.3**
  
  - [ ]* 12.11 Write property test for safety checklist enforcement
    - **Property 24: Safety Checklist Enforcement**
    - **Validates: Requirements 11.1, 11.2, 11.3**

- [ ] 13. Implement engineer-admin messaging
  - [ ] 13.1 Create messaging endpoints
    - Create message sending endpoint
    - Create message retrieval endpoint for work order
    - Store messages in database
    - _Requirements: 12.1_
  
  - [ ] 13.2 Integrate real-time notifications for messages
    - Broadcast message to recipient in real-time
    - Handle notification delivery
    - _Requirements: 12.2, 12.3_
  
  - [ ]* 13.3 Write property test for real-time messaging
    - **Property 25: Real-Time Messaging**
    - **Validates: Requirements 12.2, 12.3**

- [ ] 14. Implement administrator dashboard service
  - [ ] 14.1 Create dashboard statistics endpoint
    - Calculate total, pending, in-progress, completed complaints
    - Calculate average resolution time
    - Calculate SLA compliance rate
    - Provide breakdowns by category, urgency, geographic area
    - _Requirements: 13.1, 13.3, 13.4_
  
  - [ ] 14.2 Integrate real-time updates for dashboard
    - Subscribe to complaint changes
    - Recalculate statistics on changes
    - Broadcast updated statistics
    - _Requirements: 13.2_
  
  - [ ]* 14.3 Write property test for dashboard statistics accuracy
    - **Property 26: Dashboard Statistics Accuracy**
    - **Validates: Requirements 13.1, 13.2**
  
  - [ ]* 14.4 Write property test for statistical breakdowns
    - **Property 27: Statistical Breakdowns**
    - **Validates: Requirements 13.3, 13.4**

- [ ] 15. Implement administrator complaint management
  - [ ] 15.1 Create engineer assignment endpoint
    - Retrieve available engineers
    - Assign engineer to complaint
    - Update complaint status to "Assigned"
    - Create work order with SLA
    - Add to engineer's verification queue
    - Send email notification to citizen
    - Broadcast real-time update
    - _Requirements: 18.1, 18.2, 18.4_
  
  - [ ] 15.2 Create urgency setting endpoint
    - Update complaint urgency
    - Recalculate SLA timeline (50% reduction for Critical)
    - Update database
    - _Requirements: 19.2, 19.3_
  
  - [ ] 15.3 Create completion approval endpoint
    - Display resolution photos, safety checklist, EXIF metadata
    - Update complaint status to "Completed"
    - Upload resolution proofs to storage
    - Update map marker to green
    - Credit reward points
    - Send completion email
    - Broadcast real-time update
    - _Requirements: 20.2, 20.3, 20.5, 21.1_
  
  - [ ] 15.4 Create completion rejection endpoint
    - Return complaint to engineer with rejection notes
    - Update status back to "In Progress"
    - Notify engineer
    - _Requirements: 20.4_
  
  - [ ]* 15.5 Write property test for live complaints table updates
    - **Property 28: Live Complaints Table Updates**
    - **Validates: Requirements 14.1, 14.2, 14.3**
  
  - [ ]* 15.6 Write property test for engineer assignment workflow
    - **Property 32: Engineer Assignment Workflow**
    - **Validates: Requirements 18.2, 18.4**
  
  - [ ]* 15.7 Write property test for urgency-based SLA adjustment
    - **Property 33: Urgency-Based SLA Adjustment**
    - **Validates: Requirements 19.3**
  
  - [ ]* 15.8 Write property test for complaint sorting by urgency
    - **Property 34: Complaint Sorting by Urgency**
    - **Validates: Requirements 19.4**
  
  - [ ]* 15.9 Write property test for completion approval workflow
    - **Property 35: Completion Approval Workflow**
    - **Validates: Requirements 20.1, 20.3, 20.4**
  
  - [ ]* 15.10 Write property test for resolution proof storage
    - **Property 36: Resolution Proof Storage**
    - **Validates: Requirements 20.5**

- [ ] 16. Checkpoint - Ensure engineer and admin services work
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 17. Implement reward points service
  - [ ] 17.1 Create points crediting logic
    - Credit 10 points on complaint approval
    - Update citizen's total balance
    - Create reward_points transaction record
    - _Requirements: 21.1, 21.2_
  
  - [ ] 17.2 Create points balance endpoint
    - Retrieve citizen's total and available points
    - Calculate redeemed points
    - _Requirements: 21.4_
  
  - [ ]* 17.3 Write property test for reward points crediting
    - **Property 37: Reward Points Crediting**
    - **Validates: Requirements 21.1, 21.2**

- [ ] 18. Implement voucher generation service
  - [ ] 18.1 Create voucher redemption eligibility check
    - Verify citizen has at least 20 points
    - Enable/disable redemption UI
    - _Requirements: 22.1_
  
  - [ ] 18.2 Create voucher generation logic
    - Generate unique 12-character voucher code
    - Generate QR code using qrcode library
    - Create PDF using pdfkit or similar
    - Upload QR code and PDF to storage
    - Deduct 20 points from balance
    - Create voucher record
    - Send PDF via email
    - _Requirements: 22.2, 22.3, 22.4, 22.6_
  
  - [ ] 18.3 Create voucher listing endpoint
    - Retrieve all vouchers for citizen
    - Include status and expiry information
    - _Requirements: 22.5_
  
  - [ ]* 18.4 Write property test for voucher redemption eligibility
    - **Property 38: Voucher Redemption Eligibility**
    - **Validates: Requirements 22.1**
  
  - [ ]* 18.5 Write property test for points deduction on redemption
    - **Property 39: Points Deduction on Redemption**
    - **Validates: Requirements 22.2**
  
  - [ ]* 18.6 Write property test for voucher generation
    - **Property 40: Voucher Generation**
    - **Validates: Requirements 22.3, 22.4, 22.6**

- [ ] 19. Implement data privacy and anonymization
  - [ ] 19.1 Create anonymization middleware for admin views
    - Replace citizen email/phone with anonymized ID
    - Filter out PII from API responses
    - Apply to all admin endpoints
    - _Requirements: 23.1, 23.2_
  
  - [ ] 19.2 Create anonymized reporting utilities
    - Generate reports using anonymized citizen IDs
    - Ensure no PII leakage
    - _Requirements: 23.3_
  
  - [ ]* 19.3 Write property test for citizen data anonymization
    - **Property 41: Citizen Data Anonymization**
    - **Validates: Requirements 23.1, 23.2, 23.3**

- [ ] 20. Implement API error handling and validation
  - [ ] 20.1 Create global error handler middleware
    - Catch all errors
    - Return structured error responses
    - Log errors with stack traces
    - _Requirements: 27.3_
  
  - [ ] 20.2 Create input validation schemas
    - Define validation schemas for all endpoints using Joi or Zod
    - Validate request bodies, params, and query strings
    - _Requirements: 27.5_
  
  - [ ]* 20.3 Write property test for REST compliance
    - **Property 46: REST Compliance**
    - **Validates: Requirements 27.2**
  
  - [ ]* 20.4 Write property test for structured error responses
    - **Property 47: Structured Error Responses**
    - **Validates: Requirements 27.3**
  
  - [ ]* 20.5 Write property test for input validation
    - **Property 48: Input Validation**
    - **Validates: Requirements 27.5**

- [ ] 21. Checkpoint - Ensure all backend services are complete
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 22. Set up frontend project structure
  - [x] 22.1 Create React application with Vite
    - Initialize Vite project with React and TypeScript
    - Configure Tailwind CSS
    - Set up React Router for routing
    - Create folder structure (components, pages, contexts, hooks, utils)
    - _Requirements: 28.1, 28.2, 28.3_
  
  - [x] 22.2 Create shared contexts
    - Create AuthContext for authentication state
    - Create ComplaintContext for complaint data
    - Create MapContext for map state
    - _Requirements: 28.4_
  
  - [x] 22.3 Create API client utilities
    - Create axios instance with interceptors
    - Add JWT token to requests
    - Handle authentication errors
    - Implement retry logic
    - _Requirements: 27.1_

- [ ] 23. Implement citizen authentication UI
  - [x] 23.1 Create registration page
    - Create form with email and password fields
    - Validate Gmail format
    - Call registration API
    - Display success/error messages
    - _Requirements: 1.1_
  
  - [x] 23.2 Create OTP verification page
    - Create OTP input field (6 digits)
    - Call verification API
    - Store JWT token on success
    - Redirect to dashboard
    - _Requirements: 1.3, 1.4_
  
  - [x] 23.3 Create login page for engineers and admins
    - Create login form
    - Call login API
    - Store JWT token
    - Redirect based on role
    - _Requirements: 2.1, 2.2_

- [ ] 24. Implement citizen complaint submission UI
  - [x] 24.1 Create camera capture component
    - Access device camera using getUserMedia API
    - Prevent gallery uploads
    - Capture photo on button click
    - Extract EXIF metadata using exif-js
    - _Requirements: 4.1, 4.2, 4.3_
  
  - [x] 24.2 Create GPS capture utility
    - Use Geolocation API to get current position
    - Handle GPS unavailable error
    - Display error message if GPS disabled
    - _Requirements: 4.4, 4.5_
  
  - [x] 24.3 Create complaint submission form
    - Create form with title, description, category fields
    - Integrate camera capture component
    - Integrate GPS capture
    - Validate all required fields
    - Call complaint submission API
    - Display tracking ID on success
    - _Requirements: 4.6, 5.2, 6.1, 6.2_

- [ ] 25. Implement citizen complaint tracking UI
  - [x] 25.1 Create complaint tracker component
    - Input field for tracking ID
    - Call tracking API
    - Display complaint details and status
    - Subscribe to real-time status updates
    - _Requirements: 6.3, 6.4_
  
  - [x] 25.2 Create complaint history page
    - List all complaints for logged-in citizen
    - Display status, category, date
    - Click to view details
    - _Requirements: 14.1_

- [ ] 26. Implement citizen rewards UI
  - [x] 26.1 Create rewards dashboard
    - Display total points balance
    - Display available points
    - List redeemed vouchers
    - Show complaint history with points earned
    - _Requirements: 21.4_
  
  - [x] 26.2 Create voucher redemption interface
    - Display service type options
    - Enable redemption button when points >= 20
    - Call redemption API
    - Display generated voucher with QR code
    - Download PDF
    - _Requirements: 22.1, 22.2, 22.5_

- [ ] 27. Checkpoint - Ensure citizen UI is functional
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 28. Implement engineer verification queue UI
  - [x] 28.1 Create verification queue page
    - Fetch work orders for logged-in engineer
    - Display list with complaint details
    - Show location, category, description, photo
    - Display SLA deadline and remaining time
    - Sort by urgency and deadline
    - _Requirements: 8.1, 8.2, 9.2_
  
  - [x] 28.2 Create work order detail page
    - Display full complaint information
    - Show location on map with navigation link
    - Accept button to start work
    - _Requirements: 8.3, 9.4_

- [x] 29. Implement engineer work order management UI
  - [x] 29.1 Create resolution photo upload component
    - Access device camera
    - Capture current GPS coordinates
    - Upload photo with GPS data
    - Display fraud detection warnings if flagged
    - _Requirements: 10.1, 10.2, 10.3, 10.4_
  
  - [x] 29.2 Create safety checklist component
    - Display checklist items
    - Require all items to be checked
    - Prevent completion if incomplete
    - _Requirements: 11.1, 11.2, 11.3_
  
  - [x] 29.3 Create work order completion interface
    - Display resolution photos
    - Display safety checklist
    - Add completion notes field
    - Submit for admin approval
    - _Requirements: 20.1_

- [x] 30. Implement engineer-admin messaging UI
  - [x] 30.1 Create messaging component
    - Display message thread for work order
    - Input field for new messages
    - Send message button
    - Subscribe to real-time message updates
    - Display sender role and timestamp
    - _Requirements: 12.1, 12.2, 12.3_

- [ ] 31. Implement administrator dashboard UI
  - [x] 31.1 Create dashboard statistics component
    - Display total, pending, in-progress, completed counts
    - Display average resolution time
    - Display SLA compliance rate
    - Show category breakdown chart
    - Show urgency breakdown chart
    - Subscribe to real-time statistics updates
    - _Requirements: 13.1, 13.2, 13.3, 13.4_

- [ ] 32. Implement administrator complaints table UI
  - [x] 32.1 Create live complaints table component
    - Display all complaints with key details
    - Show tracking ID, category, status, location, assigned engineer
    - Subscribe to real-time table updates
    - Click row to view details
    - Display anonymized citizen IDs only
    - _Requirements: 14.1, 14.2, 14.3, 14.4, 23.1_

- [x] 33. Implement Leaflet map integration
  - [x] 33.1 Create real-time map component
    - Initialize Leaflet map
    - Restrict boundary to Gujarat state
    - Add markers for all complaints at GPS coordinates
    - Color markers: red (Pending), yellow (In Progress), green (Completed)
    - Subscribe to real-time marker updates
    - Display complaint details popup on marker click
    - _Requirements: 15.1, 15.2, 15.3, 15.4, 15.5, 15.6, 15.7, 15.8_
  
  - [x] 33.2 Create heatmap overlay
    - Add heatmap layer using Leaflet.heat plugin
    - Calculate intensity from active complaints only
    - Toggle heatmap on/off
    - Update heatmap in real-time
    - _Requirements: 16.1, 16.2, 16.3_
  
  - [x] 33.3 Create map filter controls
    - Add filter UI for category, status, urgency
    - Apply filters to visible markers
    - Update map without page refresh
    - _Requirements: 17.1, 17.2, 17.3, 17.4_
  
  - [ ]* 33.4 Write property test for map marker status colors
    - **Property 29: Map Marker Status Colors**
    - **Validates: Requirements 15.3, 15.4, 15.5, 15.6, 15.7**
  
  - [ ]* 33.5 Write property test for heatmap calculation
    - **Property 30: Heatmap Calculation**
    - **Validates: Requirements 16.2, 16.3**
  
  - [ ]* 33.6 Write property test for map filter application
    - **Property 31: Map Filter Application**
    - **Validates: Requirements 17.1, 17.2, 17.3, 17.4**

- [x] 34. Implement administrator assignment and approval UI
  - [x] 34.1 Create engineer assignment interface
    - Display list of available engineers
    - Show engineer workload and specializations
    - Assign button to assign engineer
    - Set urgency dropdown
    - _Requirements: 18.1, 19.1, 19.2_
  
  - [x] 34.2 Create completion review interface
    - Display resolution photos
    - Display safety checklist
    - Display EXIF metadata
    - Approve button to complete complaint
    - Reject button with notes field
    - _Requirements: 20.2, 20.3, 20.4_

- [x] 35. Checkpoint - Ensure all UI components are functional
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 36. Implement performance optimizations
  - [ ] 36.1 Optimize map rendering for large datasets
    - Implement marker clustering for dense areas
    - Use virtual scrolling for complaints table
    - Lazy load images
    - _Requirements: 30.1_
  
  - [ ] 36.2 Optimize API response times
    - Add database query indexes
    - Implement caching for frequently accessed data
    - Optimize N+1 queries
    - _Requirements: 30.2_
  
  - [ ] 36.3 Optimize real-time update performance
    - Batch real-time updates
    - Debounce frequent updates
    - Optimize WebSocket message size
    - _Requirements: 30.3_
  
  - [ ]* 36.4 Write property test for map rendering performance
    - **Property 49: Map Rendering Performance**
    - **Validates: Requirements 30.1**
  
  - [ ]* 36.5 Write property test for complaint submission performance
    - **Property 50: Complaint Submission Performance**
    - **Validates: Requirements 30.2**
  
  - [ ]* 36.6 Write property test for voucher generation performance
    - **Property 51: Voucher Generation Performance**
    - **Validates: Requirements 30.4**

- [ ] 37. Implement deployment configuration
  - [ ] 37.1 Configure frontend deployment to Netlify
    - Create netlify.toml configuration
    - Set up environment variables
    - Configure build command and publish directory
    - Enable HTTPS
    - _Requirements: 29.1, 29.5_
  
  - [ ] 37.2 Configure backend deployment to Render
    - Create render.yaml configuration
    - Set up environment variables
    - Configure start command
    - Enable HTTPS
    - _Requirements: 29.2, 29.5_
  
  - [ ] 37.3 Configure Supabase connection
    - Set up Supabase project
    - Configure database connection string
    - Set up storage buckets
    - Configure Row Level Security policies
    - _Requirements: 29.3_
  
  - [ ] 37.4 Set up CI/CD pipeline
    - Configure GitHub Actions or similar
    - Run tests on every commit
    - Deploy on successful tests
    - _Requirements: 29.4_

- [ ] 38. Write integration tests
  - [ ]* 38.1 Write end-to-end test for citizen workflow
    - Test registration → OTP verification → complaint submission → tracking
  
  - [ ]* 38.2 Write end-to-end test for engineer workflow
    - Test login → view queue → accept work order → upload photos → complete
  
  - [ ]* 38.3 Write end-to-end test for admin workflow
    - Test login → view dashboard → assign engineer → approve completion → credit points
  
  - [ ]* 38.4 Write end-to-end test for reward workflow
    - Test complaint approval → points credit → voucher redemption → email delivery

- [ ] 39. Final checkpoint - Complete system testing
  - Run all unit tests, property tests, and integration tests
  - Verify all 51 correctness properties pass
  - Test real-time updates across multiple clients
  - Verify email delivery
  - Test map with large dataset
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 40. Documentation and handoff
  - [ ] 40.1 Create API documentation
    - Document all endpoints with request/response examples
    - Include authentication requirements
    - Document error codes
  
  - [ ] 40.2 Create deployment guide
    - Document environment variables
    - Document deployment steps for Netlify and Render
    - Document Supabase setup
  
  - [ ] 40.3 Create user guides
    - Create citizen user guide
    - Create engineer user guide
    - Create administrator user guide

## Notes

- Tasks marked with `*` are optional testing tasks and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation at key milestones
- Property tests validate universal correctness properties with 100+ iterations
- Unit tests validate specific examples and edge cases
- The implementation follows a bottom-up approach: infrastructure → services → UI
- Real-time functionality is integrated throughout to ensure live updates
- Security measures (authentication, authorization, rate limiting, input sanitization) are implemented early
- Performance optimizations are applied after core functionality is complete
- All 51 correctness properties from the design document are mapped to property-based tests
