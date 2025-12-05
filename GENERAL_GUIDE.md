# SPE Evaluation System - General Guide

## System Overview

The **SPE (Society of Petroleum Engineers) Evaluation System** is a comprehensive web-based platform designed to streamline task management, submission tracking, and performance evaluation for committee-based organizations.

---

## Table of Contents

1. [Introduction](#introduction)
2. [System Architecture](#system-architecture)
3. [Key Concepts](#key-concepts)
4. [User Roles and Permissions](#user-roles-and-permissions)
5. [Core Features](#core-features)
6. [Workflows](#workflows)
7. [Security Features](#security-features)
8. [Technical Specifications](#technical-specifications)
9. [Best Practices](#best-practices)
10. [FAQ](#faq)

---

## Introduction

### Purpose

The SPE Evaluation System provides:
- **Centralized task management** for multiple committees
- **Automated performance tracking** based on submission scores
- **Streamlined review process** with feedback mechanisms
- **Comprehensive reporting** and analytics
- **Role-based access control** for security
- **Separate member and staff interfaces** for clarity

### Benefits

**For Organizations:**
- Improved task completion rates
- Better performance tracking
- Data-driven insights
- Reduced administrative overhead
- Audit trail for all activities

**For Committees:**
- Easy task assignment
- Transparent evaluation process
- Performance analytics
- Member engagement tracking
- Historical data access

**For Members:**
- Clear task visibility
- Easy submission process
- Real-time performance feedback
- Progress tracking
- Achievement recognition

---

## System Architecture

### Components

```
┌─────────────────────────────────────────────────┐
│           SPE Evaluation System                 │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌────────────┐  ┌──────────────┐             │
│  │   Admin    │  │    Staff     │             │
│  │  Portal    │  │   Portal     │             │
│  └────────────┘  └──────────────┘             │
│                                                 │
│  ┌──────────────────────────────────────┐     │
│  │         Member Portal                 │     │
│  └──────────────────────────────────────┘     │
│                                                 │
│  ┌──────────────────────────────────────┐     │
│  │     Core Management System            │     │
│  │  - Tasks  - Submissions  - Reviews    │     │
│  │  - Users  - Committees   - Reports    │     │
│  └──────────────────────────────────────┘     │
│                                                 │
│  ┌──────────────────────────────────────┐     │
│  │         Database Layer                │     │
│  │  - Users  - Tasks  - Submissions      │     │
│  │  - Roles  - Permissions - Committees  │     │
│  └──────────────────────────────────────┘     │
└─────────────────────────────────────────────────┘
```

### Technology Stack

- **Backend**: Laravel 12 (PHP 8.3+)
- **Frontend**: React 19 with Inertia.js v2
- **UI Framework**: Tailwind CSS v4
- **Authentication**: Laravel Fortify with 2FA support
- **Authorization**: Spatie Laravel Permission
- **Database**: SQLite (configurable to MySQL/PostgreSQL)

---

## Key Concepts

### 1. Committees

**Definition**: Groups of members working together on related tasks.

**Characteristics**:
- Have a unique name and code (e.g., "Technical Committee" - CODE: TC)
- Can have multiple members
- Can have multiple staff members managing them
- Can create and assign tasks
- Track collective performance

**Use Cases**:
- Technical Committee
- Events Committee
- Marketing Committee
- Research Committee
- Training Committee

### 2. Tasks

**Definition**: Assignments created by staff for committee members to complete.

**Properties**:
- **Title**: Short name
- **Description**: Detailed instructions
- **Committee**: Which group it's assigned to
- **Due Date**: Submission deadline
- **Priority**: Low, Medium, or High
- **Max Score**: Maximum points possible
- **Status**: Active (visible) or Inactive (hidden)
- **Creator**: Staff member who created it

**Lifecycle**:
1. Staff creates task
2. Members see task
3. Members submit work
4. Staff reviews submissions
5. Task can be edited or deactivated

### 3. Submissions

**Definition**: Member's completed work submitted for a task.

**Components**:
- **Submission Note**: Text description of work done
- **Attachment**: Optional file upload (PDF, DOC, images)
- **Status**: Pending, Approved, or Rejected
- **Score**: Points awarded (only if approved)
- **Feedback**: Reviewer's comments
- **Timestamps**: Submitted and reviewed dates
- **Reviewer**: Staff member who reviewed

**States**:
- **Pending**: Awaiting review
- **Approved**: Accepted with score
- **Rejected**: Not accepted

### 4. Performance Score

**Definition**: Calculated metric representing member's overall performance.

**Calculation**:
```
Performance Score = Average of all approved submission percentages

Formula:
(Score₁/MaxScore₁ + Score₂/MaxScore₂ + ... + Scoreₙ/MaxScoreₙ) / n × 100

Example:
Task 1: 15/20 = 75%
Task 2: 8/10 = 80%
Task 3: 45/50 = 90%
Performance Score = (75 + 80 + 90) / 3 = 81.67%
```

**Characteristics**:
- Updated automatically after each approval
- Based only on approved submissions
- Rejected submissions don't affect score
- Shown as percentage (0-100%)
- Used for ranking and reports

### 5. Reviews

**Definition**: Staff evaluation of member submissions.

**Process**:
1. Staff views pending submission
2. Reviews submission content and attachments
3. Makes decision: Approve or Reject
4. If approving: Assigns score (0 to max score)
5. Provides feedback (required for rejection, optional for approval)
6. System records reviewer, timestamp, and decision
7. Member's performance score recalculates (if approved)

---

## User Roles and Permissions

### Role Hierarchy

```
┌─────────────┐
│    Admin    │ ← Full system access
├─────────────┤
│   Manager   │ ← Multi-committee management
│     Head    │ ← Committee leadership
│ EvalLeader  │ ← Evaluation focus
├─────────────┤
│   Member    │ ← Task completion
└─────────────┘
```

### Detailed Permissions

#### Admin
**Access**: Everything
- Full user management (create, edit, delete staff)
- Full member management (separate interface)
- All committee access
- System-wide reports
- Configuration settings
- Can act as any other role

#### Manager
**Access**: Multiple committees
- Create and manage tasks
- Review all submissions in assigned committees
- View committee reports
- Access performance analytics
- Cannot manage users

#### Head
**Access**: Committee leadership
- Create and manage tasks
- Review submissions
- View committee reports
- Monitor member performance
- Lead committee activities

#### Evaluation Leader
**Access**: Review-focused
- Review submissions
- View reports
- Access performance data
- Cannot create tasks
- Specialized evaluation role

#### Member
**Access**: Task completion
- View assigned tasks (from their committees only)
- Submit task completions
- View own submissions and feedback
- Track own performance score
- Cannot see other members' data

### Permission Matrix

| Feature | Admin | Manager | Head | EvalLeader | Member |
|---------|-------|---------|------|------------|--------|
| Create Tasks | ✅ | ✅ | ✅ | ❌ | ❌ |
| Edit Tasks | ✅ | ✅ | ✅ | ❌ | ❌ |
| Submit Tasks | ❌ | ❌ | ❌ | ❌ | ✅ |
| Review Submissions | ✅ | ✅ | ✅ | ✅ | ❌ |
| View All Submissions | ✅ | ✅* | ✅* | ✅* | ❌ |
| Manage Users | ✅ | ❌ | ❌ | ❌ | ❌ |
| Manage Members | ✅ | ❌ | ❌ | ❌ | ❌ |
| View Reports | ✅ | ✅* | ✅* | ✅* | ❌ |
| Export Data | ✅ | ✅* | ✅* | ✅* | ❌ |
| System Settings | ✅ | ❌ | ❌ | ❌ | ❌ |

*\*Limited to assigned committees*

---

## Core Features

### 1. Task Management

**Creation**:
- Staff creates tasks with detailed requirements
- Assign to specific committee
- Set deadlines and priorities
- Define maximum scores
- Activate/deactivate as needed

**Organization**:
- Filter by committee
- Sort by priority or date
- Search by title
- View submission statistics
- Track completion rates

### 2. Submission System

**Member Submission**:
- Clear task instructions
- Simple submission form
- File upload support
- Confirmation messages
- Status tracking

**Staff Review**:
- Queue of pending submissions
- Detailed submission view
- Score assignment
- Feedback provision
- Quick actions

### 3. Performance Tracking

**Automatic Calculation**:
- Real-time score updates
- Percentage-based metrics
- Historical tracking
- Trend analysis
- Leaderboards

**Member Dashboard**:
- Current performance score
- Pending tasks count
- Submission history
- Committee memberships
- Achievement tracking

### 4. Reporting System

**Committee Reports**:
- Member statistics
- Task completion rates
- Average scores
- Top performers
- Recent activity

**Task Reports**:
- Individual task performance
- Member-by-member breakdown
- Submission status matrix
- Score distributions
- Completion tracking

**Monthly Reports**:
- Performance matrix (members × tasks)
- Score summaries
- Trend analysis
- Export to CSV/Excel
- Comparative analytics

**System Reports** (Admin only):
- Overall system statistics
- Committee performance comparison
- Member distribution
- Submission trends
- Approval rates

### 5. User Management

**Staff Management**:
- Create staff accounts
- Assign roles
- Set committee access
- Manage permissions
- Activity monitoring

**Member Management** (Separated):
- Create member accounts
- Assign to committees
- Track performance
- Manage status
- View detailed profiles

### 6. Authentication & Security

**Login System**:
- Separate login pages (staff vs. member)
- Secure password hashing
- Session management
- Remember me option
- Automatic logout

**Two-Factor Authentication**:
- Optional 2FA setup
- Authenticator app support
- Recovery codes
- Easy enable/disable
- Admin enforcement options

**Password Security**:
- Minimum 8 characters
- Password confirmation
- Forgot password flow
- Email verification
- Secure reset tokens

---

## Workflows

### Task Completion Workflow

```
1. STAFF CREATES TASK
   ↓
2. MEMBER SEES TASK IN THEIR LIST
   ↓
3. MEMBER SUBMITS COMPLETION
   ↓  (Status: Pending)
   ↓
4. STAFF REVIEWS SUBMISSION
   ↓
   ├─→ APPROVED (with score & feedback)
   │   ├→ Performance score recalculated
   │   └→ Member notified
   │
   └─→ REJECTED (with feedback)
       └→ Member can view feedback
```

### Review Workflow

```
STAFF LOGIN
  ↓
VIEW PENDING SUBMISSIONS
  ↓
SELECT A SUBMISSION
  ↓
REVIEW CONTENT & ATTACHMENTS
  ↓
MAKE DECISION
  ├─→ APPROVE
  │   ├→ Enter Score (0 to max)
  │   ├→ Provide Feedback (optional)
  │   ├→ Submit Review
  │   └→ System updates performance score
  │
  └─→ REJECT
      ├→ Provide Feedback (required)
      ├→ Submit Review
      └→ No score assigned
```

### Member Journey

```
NEW MEMBER
  ↓
LOGIN TO SYSTEM
  ↓
VIEW DASHBOARD
  - See performance score (0% initially)
  - See pending tasks
  - View committees
  ↓
BROWSE TASKS
  ↓
SUBMIT TASKS
  ↓
TRACK SUBMISSIONS
  - Check status
  - Read feedback
  - View scores
  ↓
MONITOR PERFORMANCE
  - Track score changes
  - Review trends
  - Set goals
```

---

## Security Features

### Authentication

**Multi-Level Security**:
- Bcrypt password hashing
- Session-based authentication
- CSRF protection
- XSS prevention
- SQL injection protection

**Two-Factor Authentication**:
- TOTP-based (Time-based One-Time Password)
- Compatible with Google Authenticator, Authy, etc.
- Recovery codes for emergency access
- User-controlled enable/disable

### Authorization

**Role-Based Access Control**:
- Spatie Laravel Permission package
- Granular permissions
- Committee-based access
- Resource policies
- Gate checks

**Data Protection**:
- Users can only see their own data (members)
- Staff limited to assigned committees
- Admin has full access
- Audit logging for sensitive actions

### Data Privacy

- Encrypted sensitive data
- Secure file uploads
- Private file storage
- No public data exposure
- GDPR-compliant data handling

---

## Technical Specifications

### System Requirements

**Server**:
- PHP 8.3 or higher
- Composer 2.0+
- Node.js 18+ and npm
- Web server (Apache/Nginx)
- Database (SQLite/MySQL/PostgreSQL)

**Client**:
- Modern web browser (Chrome, Firefox, Safari, Edge)
- JavaScript enabled
- Minimum 1024×768 screen resolution
- Stable internet connection

### Database Schema

**Key Tables**:
- `users` - All user accounts
- `roles` - User roles (admin, member, etc.)
- `permissions` - Granular permissions
- `committees` - Committee definitions
- `tasks` - Task assignments
- `task_submissions` - Member submissions
- `committee_user` - User-committee relationships
- `model_has_roles` - User-role assignments

### API Endpoints

The system uses Inertia.js, which provides automatic routing:
- RESTful resource routes
- Named routes
- Route parameters
- Middleware protection
- CSRF validation

### File Storage

**Uploads**:
- Path: `storage/app/private/task_submissions/`
- Max size: 10MB per file
- Allowed types: PDF, DOC, DOCX, JPG, PNG, GIF
- Secure access through controller

---

## Best Practices

### For System Administrators

1. **Regular Backups**
   - Daily database backups
   - Weekly full system backups
   - Test restore procedures
   - Store backups securely off-site

2. **User Management**
   - Review user accounts monthly
   - Remove inactive accounts
   - Audit role assignments
   - Monitor login activity

3. **Performance Monitoring**
   - Check server resources
   - Monitor database size
   - Review slow queries
   - Optimize as needed

4. **Security Updates**
   - Keep system updated
   - Apply security patches
   - Review access logs
   - Enforce strong passwords

### For Committee Heads

1. **Task Creation**
   - Write clear instructions
   - Set realistic deadlines
   - Assign appropriate scores
   - Review task clarity

2. **Review Process**
   - Review promptly (within 2-3 days)
   - Be consistent in grading
   - Provide helpful feedback
   - Document grading criteria

3. **Member Support**
   - Answer questions quickly
   - Provide task clarification
   - Recognize achievements
   - Support struggling members

### For Members

1. **Task Completion**
   - Read instructions fully
   - Submit before deadlines
   - Write clear notes
   - Attach relevant files

2. **Quality Focus**
   - Proofread submissions
   - Meet all requirements
   - Show your work clearly
   - Ask when unclear

3. **Performance Tracking**
   - Check score regularly
   - Learn from feedback
   - Set improvement goals
   - Celebrate progress

---

## FAQ

### General Questions

**Q: What browsers are supported?**
A: Chrome, Firefox, Safari, and Edge (latest versions)

**Q: Can I use the system on mobile?**
A: Yes, the interface is responsive and works on tablets and phones

**Q: Is my data secure?**
A: Yes, we use industry-standard security practices including encryption and secure authentication

**Q: Can I export my data?**
A: Staff and admins can export reports to CSV/Excel format

### Administrative Questions

**Q: How do I add a new committee?**
A: Contact your system administrator to create new committees

**Q: Can roles be changed?**
A: Yes, admins can modify user roles at any time

**Q: What happens to data when a user is deleted?**
A: User submissions and history are preserved for audit purposes

**Q: How many members can a committee have?**
A: No limit - committees can have as many members as needed

### Technical Questions

**Q: What happens if the file upload fails?**
A: Check file size (max 10MB) and format (PDF, DOC, DOCX, images)

**Q: Can I submit a task multiple times?**
A: No, each task can only be submitted once per member

**Q: How is performance score calculated?**
A: Average percentage of all approved submission scores

**Q: Can I see other members' scores?**
A: Members can only see their own data. Staff can see all committee members.

---

## Support

### Getting Help

**In-System**:
- Check this guide first
- Review the detailed User Guide
- Look at FAQ sections

**External**:
- Contact your committee head
- Email system administrator
- Report technical issues
- Request new features

### Reporting Issues

When reporting a problem, include:
- What you were trying to do
- What happened instead
- Error messages (if any)
- Your role in the system
- Browser and device info

---

## Glossary

- **Committee**: A group of members working on related tasks
- **Task**: An assignment created by staff for members to complete
- **Submission**: Member's completed work submitted for a task
- **Review**: Staff evaluation of a submission
- **Performance Score**: Calculated metric of member's overall achievement
- **SPE ID**: Unique Society of Petroleum Engineers identification number
- **Max Score**: Maximum points available for a task
- **Approval Rate**: Percentage of submissions approved vs. total submitted
- **2FA**: Two-Factor Authentication for enhanced security
- **CSRF**: Cross-Site Request Forgery protection
- **Role**: User's permission level (admin, staff, member)

---

## Version Information

**Current Version**: 1.0
**Release Date**: December 2025
**Platform**: Laravel 12 + React 19 + Inertia.js v2

### Changelog

**Version 1.0** - Initial Release
- Member task submission system
- Staff review and grading
- Automated performance tracking
- Comprehensive reporting
- Two-factor authentication
- Separated staff and member management
- Role-based access control
- Modern UI with dark mode support

---

## Credits

**Developed for**: Society of Petroleum Engineers (SPE)
**Technology Stack**: Laravel, React, Inertia.js, Tailwind CSS
**Design System**: SPE Events Design System

---

*This document is maintained and updated regularly. Last updated: December 2025*
