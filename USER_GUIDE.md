# SPE Evaluation System - Complete User Guide

## Table of Contents
- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [General User Guide](#general-user-guide)
- [Member Guide](#member-guide)
- [Staff Guide (Manager, Head, Evaluation Leader)](#staff-guide)
- [Admin Guide](#admin-guide)
- [Troubleshooting](#troubleshooting)

---

## Introduction

The **SPE Evaluation System** is a comprehensive task management and performance evaluation platform designed for the Society of Petroleum Engineers (SPE). The system helps manage committee members, assign tasks, track submissions, and evaluate performance.

### User Roles

The system has four main user roles:

1. **Member** - Committee members who receive and complete tasks
2. **Staff** (Manager, Head, Evaluation Leader) - Can create tasks, review submissions, and view reports
3. **Admin** - Full system access, can manage users, members, and view comprehensive reports
4. **Guest** - Can view the welcome page only

---

## Getting Started

### First Login

1. **Navigate to the login page**: Visit your organization's SPE Evaluation System URL
2. **Choose your login type**:
   - **Staff/Admin**: Use the main login page at `/login`
   - **Member**: Use the member login page at `/member/login`
3. **Enter your credentials**:
   - Email address
   - Password
4. **Two-Factor Authentication** (if enabled):
   - Enter the 6-digit code from your authenticator app
   - Or use a recovery code if you've lost access to your authenticator

### Resetting Your Password

If you forget your password:

1. Click **"Forgot your password?"** on the login page
2. Enter your registered email address
3. Check your email for a password reset link
4. Click the link and create a new password
5. Confirm your new password
6. Log in with your new credentials

### Dashboard Overview

After logging in, you'll see your dashboard with:
- **Welcome message** with your name
- **Quick stats** relevant to your role
- **Navigation sidebar** with available features
- **Theme toggle** (light/dark mode)

---

## General User Guide

### Navigation

The sidebar is your main navigation tool:

- **Dashboard**: Your home page with quick overview
- **Profile**: View and edit your personal information
- **Settings**: Configure your preferences
- **Logout**: Sign out securely

### Profile Management

Access via **Profile** in the sidebar:

1. **View Your Information**:
   - Name
   - Email
   - SPE ID (if applicable)
   - Role(s)
   - Committee memberships

2. **Update Your Profile**:
   - Click "Edit Profile"
   - Update your information
   - Save changes

3. **Change Password**:
   - Navigate to Settings → Password
   - Enter your current password
   - Enter new password (minimum 8 characters)
   - Confirm new password
   - Click "Update Password"

### Two-Factor Authentication (2FA)

Enhance your account security:

1. **Enable 2FA**:
   - Go to Settings → Two-Factor Authentication
   - Click "Enable Two-Factor Authentication"
   - Scan the QR code with your authenticator app (Google Authenticator, Authy, etc.)
   - Enter the 6-digit code to confirm
   - Save your recovery codes in a safe place

2. **Disable 2FA**:
   - Go to Settings → Two-Factor Authentication
   - Enter your password
   - Click "Disable Two-Factor Authentication"

3. **Regenerate Recovery Codes**:
   - Go to Settings → Two-Factor Authentication
   - Click "Regenerate Recovery Codes"
   - Save the new codes securely

### Theme Preferences

Switch between light and dark mode:
- Click the theme toggle icon in the top navigation
- Your preference is automatically saved

---

## Member Guide

### Overview

As a member, you can:
- View assigned tasks from your committees
- Submit task completions
- Track your submissions and their status
- View your performance score
- Monitor your committee activities

### Dashboard

Your dashboard displays:
- **Personal Information**: Name, SPE ID, Email
- **Performance Score**: Your current overall score (0-100%)
- **Your Committees**: List of committees you belong to
- **Quick Statistics**:
  - Pending Tasks: Tasks you haven't submitted yet
  - Total Submissions: All tasks you've submitted
  - Approved Submissions: Successfully completed tasks

### Viewing Tasks

1. **Navigate to Tasks**:
   - Click "Tasks" in the sidebar
   - You'll see all active tasks assigned to your committees

2. **Task Information**:
   - **Title**: Name of the task
   - **Description**: Detailed instructions
   - **Committee**: Which committee assigned this task
   - **Due Date**: Submission deadline
   - **Priority**: Low, Medium, or High
   - **Max Score**: Maximum points available
   - **Status**: Shows if you've submitted

3. **Filter Tasks**:
   - By committee
   - By submission status (pending/submitted)
   - By priority level

### Submitting Tasks

1. **Select a Task**:
   - Click on a task you want to submit
   - Or click the "Submit Task" button

2. **Review Task Details**:
   - Read the description carefully
   - Note the due date and max score
   - Check the requirements

3. **Fill the Submission Form**:
   - **Submission Note**: Describe what you've done (required)
   - **Attachment**: Upload relevant files if needed (optional)
     - Supported formats: PDF, DOC, DOCX, images
     - Maximum file size: 10MB

4. **Submit Your Work**:
   - Click "Submit Task"
   - You'll see a confirmation message
   - The task moves to "Submitted" status

### Tracking Submissions

1. **Navigate to Submissions**:
   - Click "Submissions" in the sidebar

2. **View Submission Status**:
   - **Pending**: Awaiting staff review (yellow badge)
   - **Approved**: Task accepted with score (green badge)
   - **Rejected**: Task not accepted (red badge)

3. **Submission Details**:
   - Task title and committee
   - Submission date
   - Review date (if reviewed)
   - Score (if approved): Shows "Your Score / Max Score"
   - Percentage achieved
   - Feedback from reviewer
   - Reviewer's name

### Understanding Your Performance Score

Your performance score is calculated automatically:

- **Formula**: Average of all your approved submission percentages
- **Example**: 
  - Task 1: 8/10 = 80%
  - Task 2: 18/20 = 90%
  - Task 3: 14/20 = 70%
  - **Your Performance Score**: (80 + 90 + 70) / 3 = **80.0%**

- **Score Updates**: Automatically recalculated when staff approves a submission
- **Display**: Shown on your dashboard and profile

### Best Practices for Members

1. **Check Tasks Regularly**: Look for new tasks at least twice a week
2. **Submit Before Deadlines**: Don't wait until the last minute
3. **Provide Clear Notes**: Explain your work thoroughly
4. **Attach Supporting Files**: Include evidence when applicable
5. **Review Feedback**: Learn from reviewer comments
6. **Track Your Progress**: Monitor your performance score
7. **Ask for Clarification**: Contact committee heads if task requirements are unclear

### Common Member Questions

**Q: Can I edit a submission after submitting?**
A: No, submissions are final once submitted. Double-check before clicking submit.

**Q: What happens if I miss a deadline?**
A: Late submissions may be accepted at the committee's discretion, but it's best to submit on time.

**Q: Can I resubmit a rejected task?**
A: Contact the committee head. They may allow resubmission depending on the circumstances.

**Q: How often is my performance score updated?**
A: Immediately after each submission is approved by staff.

**Q: Which committees am I part of?**
A: Check your dashboard or profile to see all your committee memberships.

---

## Staff Guide

Staff members include Managers, Heads, and Evaluation Leaders who manage committees, create tasks, and review submissions.

### Overview

As a staff member, you can:
- Create and manage tasks for your committees
- Review and grade member submissions
- View performance reports and analytics
- Track committee performance
- Export performance data

### Dashboard

Your staff dashboard shows:
- Welcome message with your role
- Quick access to key functions
- System-wide statistics

### Managing Tasks

#### Creating a New Task

1. **Navigate to Tasks**:
   - Click "Tasks" in the sidebar
   - Click "Create New Task" button

2. **Fill Task Details**:
   - **Title**: Short, descriptive name (required)
   - **Description**: Detailed instructions (required)
   - **Committee**: Select which committee this task is for (required)
   - **Due Date**: Select deadline (required)
   - **Priority**: Choose Low, Medium, or High
   - **Max Score**: Maximum points (e.g., 10, 20, 100)
   - **Status**: Active (visible to members) or Inactive

3. **Save the Task**:
   - Click "Create Task"
   - Members in the selected committee will see it immediately

#### Viewing Tasks

1. **Task List**:
   - Shows all tasks you have access to
   - Filter by committee, priority, or status
   - Search by task title

2. **Task Details**:
   - Click on any task to view details
   - See all submissions for that task
   - View member submission status

#### Editing a Task

1. Click the task you want to edit
2. Click "Edit Task" button
3. Modify the details
4. Save changes

**Note**: Editing a task doesn't affect existing submissions.

#### Deactivating a Task

1. Edit the task
2. Set "Status" to Inactive
3. Save changes
4. The task becomes hidden from members

#### Viewing Task Performance

1. Navigate to **Performance → Task Detail**
2. Select a task
3. View comprehensive statistics:
   - Total committee members
   - Submission count
   - Approval rates
   - Individual member scores
   - Not submitted list

### Reviewing Submissions

#### Viewing Submissions

1. **Navigate to Submissions**:
   - Click "Submissions" in the sidebar

2. **Filter Submissions**:
   - By status: Pending, Approved, or Rejected
   - By committee
   - By date range

3. **Submission Information**:
   - Member name and SPE ID
   - Task title
   - Submission date
   - Current status
   - Score (if graded)

#### Reviewing a Submission

1. **Select a Submission**:
   - Click on a pending submission to review

2. **Review Submission Content**:
   - Read the member's submission note
   - Download and review attachments
   - Check against task requirements

3. **Grade the Submission**:

   **To Approve**:
   - Select "Approved" from the decision dropdown
   - Enter the score (0 to max score)
   - Provide positive feedback (optional but recommended)
   - Click "Submit Review"

   **To Reject**:
   - Select "Rejected" from the decision dropdown
   - Provide constructive feedback explaining why (required)
   - Click "Submit Review"

4. **After Review**:
   - The submission status updates immediately
   - Member's performance score recalculates (if approved)
   - Member can view the feedback
   - Your name is recorded as the reviewer

### Grading Guidelines

**Scoring Tips**:
- Be consistent across similar submissions
- Consider quality, completeness, and effort
- Use the full scale (not just high scores)
- Document your reasoning in feedback

**Feedback Best Practices**:
- Be specific and constructive
- Highlight strengths and areas for improvement
- Provide actionable suggestions
- Maintain professionalism
- Be encouraging

### Performance Reports

#### Committee Reports

1. **Navigate to Reports**:
   - Click "Reports" in the sidebar

2. **View Committee Statistics**:
   - Total members in committee
   - Active tasks
   - Submission counts by status
   - Average committee score
   - Completion rate

3. **Top Performers**:
   - See highest-performing members
   - View submission counts
   - Check performance scores

4. **Task Completion Data**:
   - Each task's submission statistics
   - Approval rates per task
   - Identify problematic tasks

5. **Recent Activity**:
   - Latest submissions
   - Recent approvals/rejections
   - Timeline view

#### Member Performance Reports

1. **Navigate to Reports → Member Reports**
2. Select a member to view:
   - Personal information
   - Committee memberships
   - Performance score
   - All submissions with details
   - Submission statistics
   - Score trends

#### Task Detail Reports

1. **Navigate to Performance → Task Detail**
2. Select a task
3. View matrix of all members and their submission status:
   - Member names and SPE IDs
   - Overall performance scores
   - Submission status per task
   - Scores and percentages
   - Review information
   - Who hasn't submitted

#### Monthly Performance Reports

1. **Navigate to Performance → Monthly Report**
2. Select committee and month
3. View performance matrix:
   - Rows: All committee members
   - Columns: All tasks for that month
   - Cells: Individual scores
   - Totals and percentages per member
   - Summary statistics

4. **Export Options**:
   - **Export to CSV**: Download spreadsheet-compatible file
   - **Export to Excel**: Download formatted Excel file
   - Use for further analysis or record-keeping

### Best Practices for Staff

1. **Task Creation**:
   - Write clear, detailed descriptions
   - Set realistic deadlines
   - Assign appropriate max scores
   - Review task clarity before publishing

2. **Timely Reviews**:
   - Review submissions within 2-3 days
   - Don't let pending submissions pile up
   - Set aside regular review time

3. **Fair Grading**:
   - Use rubrics or criteria
   - Be consistent across members
   - Grade based on task requirements
   - Document your reasoning

4. **Feedback Quality**:
   - Always provide feedback
   - Be specific and helpful
   - Maintain positive tone
   - Encourage improvement

5. **Monitoring**:
   - Check reports regularly
   - Identify struggling members
   - Recognize top performers
   - Track committee trends

---

## Admin Guide

Administrators have full system access and are responsible for managing users, members, and system-wide operations.

### Overview

As an admin, you can:
- All staff capabilities
- Manage staff users (admin, manager, head, evalLeader)
- Manage committee members separately
- View system-wide reports and analytics
- Access all committees and data
- Configure system settings

### Admin Dashboard

Your dashboard displays:
- System-wide overview
- Total users, committees, tasks
- Platform statistics
- Quick access to admin functions

### Staff Management

#### Viewing Staff Users

1. **Navigate to Staff Management**:
   - Click "Staff Management" in the sidebar
   - View all admin, manager, head, and evalLeader users

2. **Staff List Shows**:
   - Name and email
   - SPE ID
   - Assigned roles
   - Committee memberships
   - Account status

#### Creating a New Staff User

1. **Click "Create New Staff"**
2. **Fill User Details**:
   - Name (required)
   - Email (required, unique)
   - SPE ID (optional)
   - Password (required, minimum 8 characters)
   - Confirm password
   - Role(s): Select one or more
     - Admin: Full system access
     - Manager: Can manage multiple committees
     - Head: Committee leadership role
     - Evaluation Leader: Can review submissions
   - Committees: Assign to committees
   - Status: Active or Inactive

3. **Save the User**:
   - Click "Create User"
   - User receives account details via email (if configured)

#### Editing Staff Users

1. Select the staff user to edit
2. Click "Edit"
3. Modify details:
   - Personal information
   - Roles
   - Committee assignments
   - Account status
4. **Change Password** (optional):
   - Enter new password
   - Leave blank to keep existing password
5. Save changes

#### Deactivating Staff Users

1. Edit the staff user
2. Set "Status" to Inactive
3. Save changes
4. User can no longer log in

**Note**: Never delete the last admin account!

### Member Management

Member management is separated from staff management for better organization.

#### Viewing Members

1. **Navigate to Member Management**:
   - Click "Member Management" in the sidebar
   - View all committee members (users with 'member' role only)

2. **Member List Shows**:
   - Name and email
   - SPE ID
   - Committees
   - Performance score
   - Account status
   - Join date

3. **Filter and Search**:
   - By committee
   - By status (active/inactive)
   - Search by name, email, or SPE ID

#### Creating a New Member

1. **Click "Create New Member"**
2. **Fill Member Details**:
   - Name (required)
   - Email (required, unique)
   - SPE ID (required for members)
   - Password (required)
   - Confirm password
   - Committees: Select one or more committees (required)
   - Status: Active or Inactive

3. **Save the Member**:
   - Click "Create Member"
   - Member is automatically assigned the 'member' role
   - Member can log in at `/member/login`

#### Editing Members

1. Select a member to edit
2. Click "Edit"
3. Modify:
   - Personal information
   - Committee assignments
   - Performance score (if manual adjustment needed)
   - Account status
4. **Change Password** (optional):
   - Enter new password
   - Leave blank to keep current password
5. Save changes

#### Viewing Member Details

1. Click on a member to view full profile:
   - Basic information
   - Committee memberships
   - Performance statistics:
     - Total submissions
     - Approved count
     - Approval rate
   - Performance score
   - Account information

#### Managing Member Committees

1. Edit the member
2. In the "Committees" section:
   - Check boxes to add to committees
   - Uncheck to remove from committees
3. Save changes
4. Member immediately sees new committee tasks

### System-Wide Reports

#### Admin Reports Dashboard

1. **Navigate to Reports** (Admin section)
2. View comprehensive system statistics:

   **System Overview**:
   - Total members and active members
   - Total committees and active committees
   - Total tasks and active tasks
   - Total submissions by status
   - Average system performance
   - Overall approval rate

   **Committee Performance**:
   - Each committee's statistics
   - Member counts
   - Task counts
   - Submission statistics
   - Average scores
   - Completion rates

   **Member Distribution**:
   - Visual breakdown of members per committee
   - Identify under/over-staffed committees

   **Submission Trends**:
   - Daily/weekly submission counts
   - Approval/rejection trends over time
   - System usage patterns

### Best Practices for Admins

1. **User Management**:
   - Regularly review user accounts
   - Deactivate unused accounts
   - Maintain proper role assignments
   - Keep contact information current

2. **Security**:
   - Encourage 2FA for all users
   - Enforce strong passwords
   - Review admin access regularly
   - Monitor login activity

3. **Data Quality**:
   - Ensure unique SPE IDs
   - Keep committee assignments accurate
   - Clean up inactive users/committees
   - Regular data audits

4. **System Monitoring**:
   - Review reports weekly
   - Track system usage
   - Identify bottlenecks
   - Address user issues promptly

5. **Communication**:
   - Keep staff informed of changes
   - Provide training as needed
   - Document procedures
   - Maintain support channels

---

## Troubleshooting

### Login Issues

**Problem**: "Invalid credentials" error
- **Solution**: 
  - Verify you're using the correct login page (staff vs. member)
  - Check your email and password
  - Use "Forgot Password" to reset if needed

**Problem**: Two-factor authentication code not working
- **Solution**:
  - Ensure your device clock is synchronized
  - Try the next code (codes refresh every 30 seconds)
  - Use a recovery code if available
  - Contact admin to reset 2FA

### Task Issues

**Problem**: Can't see a task that was assigned
- **Solution**:
  - Verify you're in the correct committee
  - Check if the task is active
  - Refresh the page
  - Contact committee head

**Problem**: Can't submit a task
- **Solution**:
  - Check if you've already submitted
  - Verify file size is under 10MB
  - Try a different file format
  - Ensure submission note is filled

### Submission Issues

**Problem**: Submission stuck in "Pending" for too long
- **Solution**:
  - Wait for staff review (typically 2-3 days)
  - Contact committee head if urgent
  - Check if staff has been notified

**Problem**: Performance score not updating
- **Solution**:
  - Refresh the page
  - Score updates only after approval
  - Check if submission was actually approved
  - Contact admin if issue persists

### General Issues

**Problem**: Page not loading or showing errors
- **Solution**:
  - Refresh the page (F5)
  - Clear browser cache
  - Try a different browser
  - Check internet connection
  - Contact technical support

**Problem**: Can't access certain features
- **Solution**:
  - Verify your role permissions
  - Check if feature requires specific role
  - Contact admin to verify access
  - Log out and log back in

---

## Additional Resources

### Keyboard Shortcuts

- **Ctrl + K**: Quick search (when implemented)
- **Ctrl + /**: Toggle sidebar
- **Esc**: Close dialogs and modals

### Contact Information

For technical support or questions:
- **System Admin**: [Contact your organization's admin]
- **Committee Heads**: [Check your committee information]
- **Email Support**: [Your organization's support email]

### System Requirements

- **Browser**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Internet**: Stable connection required
- **Screen**: Minimum 1024x768 resolution
- **JavaScript**: Must be enabled

---

## Changelog

**Version 1.0** - Initial Release
- Member task submission system
- Staff review and grading
- Performance tracking
- Report generation
- Separated staff and member management

---

## Appendix

### Glossary

- **Committee**: A group of members working on related tasks
- **Performance Score**: Average percentage of approved submission scores
- **SPE ID**: Unique Society of Petroleum Engineers identification number
- **Submission**: Member's completed task with notes and attachments
- **Review**: Staff evaluation of a submission with score and feedback
- **Max Score**: Maximum points available for a task
- **Approval Rate**: Percentage of submissions approved vs. total submissions

### Status Definitions

- **Pending**: Submission awaiting staff review
- **Approved**: Submission accepted with score
- **Rejected**: Submission not accepted
- **Active**: Task/User is currently active and visible
- **Inactive**: Task/User is hidden or disabled

---

*This guide is subject to updates. Last updated: December 2025*
