# Teen Skill Bridge - Dark Theme Complete Implementation

## Overview
This is the complete dark-themed implementation with persistent authentication, role-based dashboards, and instructions for global data synchronization.

---

## File Structure
```
teen-skill-bridge/
├── index.html (Landing/Login Page)
├── student-dashboard.html
├── job-provider-dashboard.html
├── styles.css (Dark Theme)
└── script.js
```

---

## 1. styles.css (DARK THEME)

```css
/* ========================================
   GLOBAL STYLES - DARK THEME
   ======================================== */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    /* Dark Theme Colors */
    --bg-primary: #0f172a;
    --bg-secondary: #1e293b;
    --bg-tertiary: #334155;
    --bg-card: #1e293b;
    --bg-hover: #2d3748;
    
    --primary-color: #3b82f6;
    --primary-hover: #2563eb;
    --secondary-color: #06b6d4;
    --success-color: #10b981;
    --danger-color: #ef4444;
    --warning-color: #f59e0b;
    
    --text-primary: #f1f5f9;
    --text-secondary: #94a3b8;
    --text-muted: #64748b;
    
    --border-color: #334155;
    --border-light: #475569;
    
    --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3);
    --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.5);
    --shadow-xl: 0 20px 25px -5px rgba(0, 0, 0, 0.6);
    
    --gradient-primary: linear-gradient(135deg, #3b82f6, #06b6d4);
    --gradient-secondary: linear-gradient(135deg, #8b5cf6, #ec4899);
}

body {
    font-family: 'Segoe UI', 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    color: var(--text-primary);
    line-height: 1.6;
    background-color: var(--bg-primary);
    background-image: 
        radial-gradient(circle at 20% 20%, rgba(59, 130, 246, 0.1) 0%, transparent 50%),
        radial-gradient(circle at 80% 80%, rgba(6, 182, 212, 0.1) 0%, transparent 50%);
    background-attachment: fixed;
}

/* ========================================
   LANDING PAGE STYLES
   ======================================== */
.landing-container {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

.header {
    background: var(--gradient-primary);
    color: var(--text-primary);
    padding: 3rem 2rem;
    text-align: center;
    box-shadow: var(--shadow-lg);
    position: relative;
    overflow: hidden;
}

.header::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(45deg, transparent 30%, rgba(255,255,255,0.05) 50%, transparent 70%);
    animation: shimmer 3s infinite;
}

@keyframes shimmer {
    0%, 100% { transform: translateX(-100%); }
    50% { transform: translateX(100%); }
}

.header h1 {
    font-size: 3rem;
    margin-bottom: 0.5rem;
    font-weight: 700;
    position: relative;
    z-index: 1;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
}

.tagline {
    font-size: 1.3rem;
    opacity: 0.95;
    position: relative;
    z-index: 1;
    font-weight: 300;
}

.main-content {
    flex: 1;
    max-width: 1400px;
    margin: 0 auto;
    padding: 3rem 2rem;
    width: 100%;
}

.hero-section {
    text-align: center;
    margin-bottom: 4rem;
    animation: fadeInUp 0.8s ease-out;
}

@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.hero-section h2 {
    font-size: 2.5rem;
    background: var(--gradient-primary);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 1rem;
    font-weight: 700;
}

.hero-section p {
    font-size: 1.2rem;
    color: var(--text-secondary);
    max-width: 600px;
    margin: 0 auto;
}

/* ========================================
   AUTHENTICATION CONTAINER
   ======================================== */
.auth-container {
    background: var(--bg-card);
    border-radius: 16px;
    box-shadow: var(--shadow-xl);
    padding: 2.5rem;
    max-width: 550px;
    margin: 0 auto 4rem;
    border: 1px solid var(--border-color);
    animation: fadeInUp 0.8s ease-out 0.2s backwards;
}

.auth-tabs {
    display: flex;
    gap: 1rem;
    margin-bottom: 2rem;
    background: var(--bg-secondary);
    padding: 0.5rem;
    border-radius: 12px;
}

.tab-btn {
    flex: 1;
    padding: 1rem;
    background: transparent;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 1.05rem;
    font-weight: 600;
    color: var(--text-secondary);
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    position: relative;
}

.tab-btn:hover {
    color: var(--text-primary);
    background: var(--bg-tertiary);
}

.tab-btn.active {
    background: var(--gradient-primary);
    color: white;
    box-shadow: var(--shadow);
}

.auth-form {
    display: none;
    animation: fadeIn 0.4s ease-out;
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

.auth-form.active {
    display: block;
}

.auth-form h3 {
    margin-bottom: 2rem;
    color: var(--text-primary);
    font-size: 1.5rem;
    font-weight: 600;
}

.form-group {
    margin-bottom: 1.5rem;
}

.form-group label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: 600;
    color: var(--text-secondary);
    font-size: 0.95rem;
}

.form-group input,
.form-group select,
.form-group textarea {
    width: 100%;
    padding: 0.875rem 1rem;
    background: var(--bg-secondary);
    border: 2px solid var(--border-color);
    border-radius: 10px;
    font-size: 1rem;
    color: var(--text-primary);
    transition: all 0.3s ease;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
    outline: none;
    border-color: var(--primary-color);
    background: var(--bg-tertiary);
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.form-group input::placeholder,
.form-group textarea::placeholder {
    color: var(--text-muted);
}

.btn-primary {
    width: 100%;
    padding: 1.125rem;
    background: var(--gradient-primary);
    color: white;
    border: none;
    border-radius: 10px;
    font-size: 1.05rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    box-shadow: var(--shadow);
    margin-top: 1rem;
}

.btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: var(--shadow-lg);
}

.btn-primary:active {
    transform: translateY(0);
}

.btn-secondary {
    padding: 0.75rem 1.25rem;
    background: transparent;
    color: var(--primary-color);
    border: 2px solid var(--primary-color);
    border-radius: 10px;
    font-size: 0.95rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
}

.btn-secondary:hover {
    background: var(--primary-color);
    color: white;
    transform: translateY(-2px);
    box-shadow: var(--shadow);
}

/* ========================================
   FEATURES SECTION
   ======================================== */
.features-section {
    margin: 4rem 0;
    animation: fadeInUp 0.8s ease-out 0.4s backwards;
}

.features-section h3 {
    text-align: center;
    font-size: 2.2rem;
    margin-bottom: 3rem;
    background: var(--gradient-primary);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    font-weight: 700;
}

.features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
}

.feature-card {
    background: var(--bg-card);
    padding: 2.5rem;
    border-radius: 16px;
    box-shadow: var(--shadow);
    border: 1px solid var(--border-color);
    transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    position: relative;
    overflow: hidden;
}

.feature-card::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 4px;
    background: var(--gradient-primary);
    transform: scaleX(0);
    transition: transform 0.4s ease;
}

.feature-card:hover {
    transform: translateY(-8px);
    box-shadow: var(--shadow-xl);
    border-color: var(--primary-color);
}

.feature-card:hover::before {
    transform: scaleX(1);
}

.feature-card h4 {
    font-size: 1.4rem;
    margin-bottom: 1rem;
    color: var(--text-primary);
}

.feature-card p {
    color: var(--text-secondary);
    line-height: 1.7;
}

/* ========================================
   DASHBOARD STYLES
   ======================================== */
.dashboard-container {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

.dashboard-header {
    background: var(--gradient-primary);
    color: white;
    padding: 1.5rem 2rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: var(--shadow-lg);
    position: sticky;
    top: 0;
    z-index: 100;
}

.header-left h1 {
    font-size: 1.8rem;
    font-weight: 700;
}

.subtitle {
    font-size: 0.9rem;
    opacity: 0.9;
    font-weight: 300;
}

.header-right {
    position: relative;
}

.user-profile {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    cursor: pointer;
    padding: 0.5rem 1rem;
    border-radius: 10px;
    transition: background 0.3s;
}

.user-profile:hover {
    background: rgba(255, 255, 255, 0.1);
}

.profile-icon {
    width: 45px;
    height: 45px;
    background: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    box-shadow: var(--shadow);
}

.profile-dropdown {
    display: none;
    position: absolute;
    top: calc(100% + 0.5rem);
    right: 0;
    background: var(--bg-card);
    border-radius: 12px;
    box-shadow: var(--shadow-xl);
    min-width: 180px;
    overflow: hidden;
    border: 1px solid var(--border-color);
    animation: dropdownSlide 0.3s ease-out;
}

@keyframes dropdownSlide {
    from {
        opacity: 0;
        transform: translateY(-10px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.profile-dropdown.show {
    display: block;
}

.profile-dropdown a {
    display: block;
    padding: 1rem 1.25rem;
    color: var(--text-primary);
    text-decoration: none;
    transition: background 0.3s;
    border-bottom: 1px solid var(--border-color);
}

.profile-dropdown a:last-child {
    border-bottom: none;
}

.profile-dropdown a:hover {
    background: var(--bg-tertiary);
    color: var(--primary-color);
}

.dashboard-main {
    flex: 1;
    max-width: 1600px;
    margin: 0 auto;
    padding: 2rem;
    width: 100%;
}

.dashboard-tabs {
    display: flex;
    gap: 1rem;
    margin-bottom: 2rem;
    background: var(--bg-card);
    padding: 1rem;
    border-radius: 16px;
    box-shadow: var(--shadow);
    border: 1px solid var(--border-color);
}

.dashboard-tabs .tab-btn {
    flex: 1;
    padding: 1.125rem;
    font-size: 1.1rem;
}

.tab-content {
    display: none;
    background: var(--bg-card);
    padding: 2.5rem;
    border-radius: 16px;
    box-shadow: var(--shadow);
    border: 1px solid var(--border-color);
    animation: fadeInUp 0.5s ease-out;
}

.tab-content.active {
    display: block;
}

.tab-content h2 {
    margin-bottom: 0.75rem;
    color: var(--text-primary);
    font-size: 2rem;
    font-weight: 700;
}

.tab-description {
    color: var(--text-secondary);
    margin-bottom: 2.5rem;
    font-size: 1.05rem;
}

/* ========================================
   LEARNING TAB
   ======================================== */
.content-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 2rem;
}

.course-card {
    background: var(--bg-secondary);
    padding: 2rem;
    border-radius: 14px;
    border: 1px solid var(--border-color);
    transition: all 0.4s ease;
    position: relative;
    overflow: hidden;
}

.course-card::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 3px;
    background: var(--gradient-primary);
    transform: scaleX(0);
    transition: transform 0.4s ease;
}

.course-card:hover {
    border-color: var(--primary-color);
    transform: translateY(-5px);
    box-shadow: var(--shadow-lg);
}

.course-card:hover::before {
    transform: scaleX(1);
}

.course-card h3 {
    margin-bottom: 1rem;
    color: var(--text-primary);
    font-size: 1.3rem;
}

.course-card p {
    color: var(--text-secondary);
    margin-bottom: 1.25rem;
    line-height: 1.6;
}

.course-meta {
    display: flex;
    gap: 1.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-muted);
}

/* ========================================
   EARNING TAB - JOB LISTINGS
   ======================================== */
.job-listings {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
}

.job-card {
    background: var(--bg-secondary);
    padding: 2rem;
    border-radius: 14px;
    border: 1px solid var(--border-color);
    transition: all 0.4s ease;
}

.job-card:hover {
    border-color: var(--primary-color);
    box-shadow: var(--shadow-lg);
    transform: translateX(8px);
}

.job-header {
    display: flex;
    justify-content: space-between;
    align-items: start;
    margin-bottom: 1.25rem;
}

.job-title {
    font-size: 1.5rem;
    color: var(--text-primary);
    margin-bottom: 0.5rem;
    font-weight: 600;
}

.job-type {
    display: inline-block;
    padding: 0.4rem 1rem;
    background: var(--gradient-primary);
    color: white;
    border-radius: 20px;
    font-size: 0.85rem;
    font-weight: 600;
}

.job-description {
    color: var(--text-secondary);
    margin-bottom: 1.5rem;
    line-height: 1.7;
}

.job-details {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
    margin-bottom: 1.5rem;
    font-size: 0.95rem;
}

.job-detail-item {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    color: var(--text-secondary);
}

/* ========================================
   PROFILE TAB
   ======================================== */
.profile-container {
    max-width: 900px;
}

.profile-header {
    display: flex;
    align-items: center;
    gap: 2.5rem;
    padding: 2.5rem;
    background: var(--bg-secondary);
    border-radius: 16px;
    margin-bottom: 2.5rem;
    border: 1px solid var(--border-color);
}

.profile-avatar {
    width: 120px;
    height: 120px;
    background: var(--gradient-primary);
    color: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 3.5rem;
    box-shadow: var(--shadow-lg);
    flex-shrink: 0;
}

.profile-info h3 {
    font-size: 2rem;
    margin-bottom: 0.5rem;
    color: var(--text-primary);
}

.profile-info p {
    color: var(--text-secondary);
    margin-bottom: 1rem;
    font-size: 1.05rem;
}

.role-badge {
    display: inline-block;
    padding: 0.5rem 1.25rem;
    background: var(--success-color);
    color: white;
    border-radius: 20px;
    font-size: 0.9rem;
    font-weight: 600;
}

.profile-details h4 {
    margin: 2.5rem 0 1.5rem;
    color: var(--text-primary);
    font-size: 1.4rem;
}

.skills-container {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    margin-bottom: 2.5rem;
}

.skill-tag {
    padding: 0.6rem 1.25rem;
    background: var(--gradient-primary);
    color: white;
    border-radius: 20px;
    font-size: 0.95rem;
    font-weight: 500;
}

.info-row {
    display: flex;
    justify-content: space-between;
    padding: 1.25rem;
    background: var(--bg-secondary);
    border-radius: 10px;
    margin-bottom: 0.75rem;
    border: 1px solid var(--border-color);
    transition: all 0.3s ease;
}

.info-row:hover {
    border-color: var(--primary-color);
    background: var(--bg-tertiary);
}

.info-row label {
    font-weight: 600;
    color: var(--text-secondary);
}

.info-row span {
    color: var(--text-primary);
}

/* ========================================
   JOB PROVIDER DASHBOARD
   ======================================== */
.provider-content h2 {
    margin-bottom: 2.5rem;
    color: var(--text-primary);
    font-size: 2rem;
}

.post-job-section,
.posted-jobs-section,
.enrolled-students-section {
    margin-bottom: 3.5rem;
}

.post-job-section h3,
.posted-jobs-section h3,
.enrolled-students-section h3 {
    margin-bottom: 1.5rem;
    color: var(--text-primary);
    font-size: 1.6rem;
}

.section-description {
    color: var(--text-secondary);
    margin-bottom: 2rem;
    font-size: 1.05rem;
}

.job-form {
    background: var(--bg-secondary);
    padding: 2.5rem;
    border-radius: 16px;
    border: 1px solid var(--border-color);
}

.form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
}

.jobs-list {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
}

.posted-job-card {
    background: var(--bg-secondary);
    padding: 2rem;
    border-radius: 14px;
    border: 1px solid var(--border-color);
    transition: all 0.3s ease;
}

.posted-job-card:hover {
    border-color: var(--primary-color);
    box-shadow: var(--shadow-lg);
}

.posted-job-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1.25rem;
}

.delete-btn {
    padding: 0.75rem 1.25rem;
    background: var(--danger-color);
    color: white;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    font-size: 0.95rem;
    font-weight: 600;
    transition: all 0.3s ease;
}

.delete-btn:hover {
    background: #dc2626;
    transform: translateY(-2px);
    box-shadow: var(--shadow);
}

/* ========================================
   STUDENTS LIST
   ======================================== */
.students-list {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 1.5rem;
}

.student-card {
    background: var(--bg-secondary);
    padding: 2rem;
    border-radius: 14px;
    border: 1px solid var(--border-color);
    transition: all 0.4s ease;
}

.student-card:hover {
    border-color: var(--primary-color);
    transform: translateY(-5px);
    box-shadow: var(--shadow-lg);
}

.student-info {
    display: flex;
    align-items: center;
    gap: 1.25rem;
    margin-bottom: 1.5rem;
}

.student-avatar {
    width: 70px;
    height: 70px;
    background: var(--gradient-primary);
    color: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 2rem;
    flex-shrink: 0;
}

.student-details h4 {
    margin-bottom: 0.4rem;
    color: var(--text-primary);
    font-size: 1.2rem;
}

.student-details p {
    color: var(--text-secondary);
    font-size: 0.95rem;
}

.student-meta {
    font-size: 0.9rem;
    color: var(--text-secondary);
    line-height: 1.8;
}

.student-meta p {
    margin-bottom: 0.5rem;
}

.student-meta strong {
    color: var(--text-primary);
}

/* ========================================
   FOOTER STYLES
   ======================================== */
.footer {
    background: var(--bg-secondary);
    color: var(--text-primary);
    padding: 3rem 2rem 2rem;
    margin-top: auto;
    border-top: 1px solid var(--border-color);
}

.footer-content {
    max-width: 1400px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 3rem;
    margin-bottom: 2rem;
}

.footer-section h4 {
    margin-bottom: 1.25rem;
    font-size: 1.3rem;
    color: var(--text-primary);
}

.social-links {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

.social-links a {
    color: var(--text-secondary);
    text-decoration: none;
    transition: all 0.3s ease;
    font-size: 1.05rem;
}

.social-links a:hover {
    color: var(--primary-color);
    transform: translateX(5px);
}

.footer-section p {
    margin-bottom: 0.75rem;
    color: var(--text-secondary);
    font-size: 1.05rem;
}

.copyright {
    text-align: center;
    padding-top: 2rem;
    border-top: 1px solid var(--border-color);
}

.copyright p {
    color: var(--text-muted);
    font-size: 0.95rem;
    margin-bottom: 0.5rem;
}

/* ========================================
   ALERT MESSAGES
   ======================================== */
.alert {
    padding: 1.25rem 1.5rem;
    border-radius: 12px;
    margin-bottom: 1.5rem;
    font-weight: 500;
    border-left: 4px solid;
}

.alert-success {
    background: rgba(16, 185, 129, 0.1);
    color: #10b981;
    border-color: var(--success-color);
}

.alert-error {
    background: rgba(239, 68, 68, 0.1);
    color: #ef4444;
    border-color: var(--danger-color);
}

.alert-info {
    background: rgba(59, 130, 246, 0.1);
    color: var(--primary-color);
    border-color: var(--primary-color);
}

/* ========================================
   RESPONSIVE DESIGN
   ======================================== */
@media (max-width: 768px) {
    .header h1 {
        font-size: 2rem;
    }

    .hero-section h2 {
        font-size: 1.8rem;
    }

    .dashboard-header {
        flex-direction: column;
        gap: 1rem;
        text-align: center;
    }

    .dashboard-tabs {
        flex-direction: column;
    }

    .form-row {
        grid-template-columns: 1fr;
    }

    .footer-content {
        grid-template-columns: 1fr;
    }

    .profile-header {
        flex-direction: column;
        text-align: center;
    }

    .content-grid,
    .students-list {
        grid-template-columns: 1fr;
    }
}

/* ========================================
   CUSTOM SCROLLBAR (DARK THEME)
   ======================================== */
::-webkit-scrollbar {
    width: 12px;
}

::-webkit-scrollbar-track {
    background: var(--bg-primary);
}

::-webkit-scrollbar-thumb {
    background: var(--bg-tertiary);
    border-radius: 6px;
}

::-webkit-scrollbar-thumb:hover {
    background: var(--primary-color);
}

/* ========================================
   LOADING ANIMATION
   ======================================== */
.loading {
    display: inline-block;
    width: 20px;
    height: 20px;
    border: 3px solid rgba(255,255,255,.3);
    border-radius: 50%;
    border-top-color: var(--primary-color);
    animation: spin 1s ease-in-out infinite;
}

@keyframes spin {
    to { transform: rotate(360deg); }
}
```

---

## 2. GLOBAL DATA SYNC INSTRUCTIONS

### Option 1: Using Firebase (Recommended - Free & Easy)

**Step 1: Setup Firebase**

1. Go to https://firebase.google.com/
2. Click "Get Started" and create a new project
3. Name it "Teen Skill Bridge"
4. Enable Google Analytics (optional)
5. Go to "Build" → "Realtime Database"
6. Click "Create Database"
7. Start in "Test mode" (we'll secure it later)

**Step 2: Get Firebase Config**

1. Go to Project Settings (gear icon)
2. Scroll down to "Your apps"
3. Click the web icon (</>)
4. Register your app: "Teen Skill Bridge Web"
5. Copy the Firebase config object

**Step 3: Update Your HTML Files**

Add this BEFORE the closing `</body>` tag in all three HTML files:

```html
<!-- Firebase SDK -->
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-database-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-auth-compat.js"></script>

<!-- Firebase Configuration -->
<script>
// Replace with YOUR Firebase config
const firebaseConfig = {
  apiKey: "YOUR-API-KEY",
  authDomain: "YOUR-PROJECT.firebaseapp.com",
  databaseURL: "https://YOUR-PROJECT.firebaseio.com",
  projectId: "YOUR-PROJECT-ID",
  storageBucket: "YOUR-PROJECT.appspot.com",
  messagingSenderId: "YOUR-SENDER-ID",
  appId: "YOUR-APP-ID"
};

// Initialize Firebase
firebase.initializeApp(firebaseConfig);
const database = firebase.database();
const auth = firebase.auth();
</script>
```

**Step 4: Replace script.js with Firebase Version**

Create a new `script-firebase.js` file:

```javascript
// ========================================
// FIREBASE GLOBAL DATA SYNC
// ========================================

const db = firebase.database();

// ========================================
// Authentication Functions
// ========================================

function showTab(tabName) {
    const loginForm = document.getElementById('login-form');
    const signupForm = document.getElementById('signup-form');
    const tabBtns = document.querySelectorAll('.auth-tabs .tab-btn');
    
    tabBtns.forEach(btn => btn.classList.remove('active'));
    
    if (tabName === 'login') {
        loginForm.classList.add('active');
        signupForm.classList.remove('active');
        tabBtns[0].classList.add('active');
    } else {
        loginForm.classList.remove('active');
        signupForm.classList.add('active');
        tabBtns[1].classList.add('active');
    }
}

// Handle Login
async function handleLogin(event) {
    event.preventDefault();
    
    const email = document.getElementById('login-email').value;
    const password = document.getElementById('login-password').value;
    
    try {
        // Check user exists in database
        const usersRef = db.ref('users');
        const snapshot = await usersRef.orderByChild('email').equalTo(email).once('value');
        
        if (!snapshot.exists()) {
            alert('User not found. Please sign up first.');
            return;
        }
        
        const users = snapshot.val();
        const userId = Object.keys(users)[0];
        const user = users[userId];
        
        // Simple password check (in production, use Firebase Auth)
        if (user.password !== password) {
            alert('Invalid password. Please try again.');
            return;
        }
        
        // Store current user session
        localStorage.setItem('currentUserId', userId);
        localStorage.setItem('currentUserEmail', email);
        localStorage.setItem('currentUserRole', user.role);
        
        // Redirect based on role
        if (user.role === 'student') {
            window.location.href = 'student-dashboard.html';
        } else if (user.role === 'job-provider') {
            window.location.href = 'job-provider-dashboard.html';
        }
    } catch (error) {
        console.error('Login error:', error);
        alert('An error occurred during login. Please try again.');
    }
}

// Handle Signup
async function handleSignup(event) {
    event.preventDefault();
    
    const name = document.getElementById('signup-name').value;
    const email = document.getElementById('signup-email').value;
    const password = document.getElementById('signup-password').value;
    const role = document.getElementById('signup-role').value;
    
    try {
        // Check if user already exists
        const usersRef = db.ref('users');
        const snapshot = await usersRef.orderByChild('email').equalTo(email).once('value');
        
        if (snapshot.exists()) {
            alert('An account with this email already exists. Please login instead.');
            return;
        }
        
        // Create new user
        const newUserRef = usersRef.push();
        const userId = newUserRef.key;
        
        await newUserRef.set({
            id: userId,
            name,
            email,
            password, // In production, hash this!
            role,
            createdAt: new Date().toISOString(),
            skills: role === 'student' ? [] : null,
            jobsApplied: role === 'student' ? 0 : null,
            coursesEnrolled: role === 'student' ? 0 : null
        });
        
        // Store current user session
        localStorage.setItem('currentUserId', userId);
        localStorage.setItem('currentUserEmail', email);
        localStorage.setItem('currentUserRole', role);
        
        // Redirect based on role
        if (role === 'student') {
            window.location.href = 'student-dashboard.html';
        } else if (role === 'job-provider') {
            window.location.href = 'job-provider-dashboard.html';
        }
    } catch (error) {
        console.error('Signup error:', error);
        alert('An error occurred during signup. Please try again.');
    }
}

// Logout
function logout() {
    localStorage.clear();
    window.location.href = 'index.html';
}

// ========================================
// Dashboard Functions
// ========================================

// Check if user is logged in
async function checkAuth() {
    const userId = localStorage.getItem('currentUserId');
    if (!userId) {
        window.location.href = 'index.html';
        return null;
    }
    
    try {
        const snapshot = await db.ref(`users/${userId}`).once('value');
        return snapshot.val();
    } catch (error) {
        console.error('Auth check error:', error);
        window.location.href = 'index.html';
        return null;
    }
}

// Toggle profile dropdown
function toggleProfileMenu() {
    const dropdown = document.getElementById('profile-dropdown');
    dropdown.classList.toggle('show');
}

// Close dropdown when clicking outside
document.addEventListener('click', (e) => {
    const profile = document.querySelector('.user-profile');
    const dropdown = document.getElementById('profile-dropdown');
    
    if (dropdown && profile && !profile.contains(e.target)) {
        dropdown.classList.remove('show');
    }
});

// ========================================
// Student Dashboard Functions
// ========================================

// Switch tabs
function switchTab(tabName) {
    const tabs = document.querySelectorAll('.tab-content');
    const btns = document.querySelectorAll('.dashboard-tabs .tab-btn');
    
    tabs.forEach(tab => tab.classList.remove('active'));
    btns.forEach(btn => btn.classList.remove('active'));
    
    document.getElementById(`${tabName}-tab`).classList.add('active');
    event.target.classList.add('active');
}

// Show profile tab
function showProfileTab() {
    const tabs = document.querySelectorAll('.tab-content');
    const btns = document.querySelectorAll('.dashboard-tabs .tab-btn');
    
    tabs.forEach(tab => tab.classList.remove('active'));
    btns.forEach(btn => btn.classList.remove('active'));
    
    document.getElementById('profile-tab').classList.add('active');
    btns[2].classList.add('active');
    
    const dropdown = document.getElementById('profile-dropdown');
    if (dropdown) dropdown.classList.remove('show');
}

// Load student data
async function loadStudentData() {
    const user = await checkAuth();
    if (!user || user.role !== 'student') return;
    
    // Update header
    document.getElementById('student-name').textContent = user.name;
    
    // Update profile tab
    document.getElementById('profile-name').textContent = user.name;
    document.getElementById('profile-email').textContent = user.email;
    document.getElementById('account-created').textContent = new Date(user.createdAt).toLocaleDateString();
    document.getElementById('jobs-applied').textContent = user.jobsApplied || 0;
    document.getElementById('courses-enrolled').textContent = user.coursesEnrolled || 0;
    
    // Load job listings
    loadJobListings();
}

// Load job listings (REAL-TIME)
function loadJobListings() {
    const jobListingsContainer = document.getElementById('job-listings');
    
    // Listen for real-time updates
    db.ref('jobs').on('value', (snapshot) => {
        const jobs = snapshot.val();
        
        if (!jobs) {
            jobListingsContainer.innerHTML = `
                <div class="alert alert-info">
                    No job opportunities available at the moment. Check back soon!
                </div>
            `;
            return;
        }
        
        const jobsArray = Object.values(jobs);
        
        jobListingsContainer.innerHTML = jobsArray.map(job => `
            <div class="job-card">
                <div class="job-header">
                    <div>
                        <h3 class="job-title">${job.title}</h3>
                        <span class="job-type">${job.type}</span>
                    </div>
                </div>
                <p class="job-description">${job.description}</p>
                <div class="job-details">
                    <div class="job-detail-item">💰 ${job.pay}</div>
                    <div class="job-detail-item">🎯 ${job.skills}</div>
                    <div class="job-detail-item">📅 ${new Date(job.postedAt).toLocaleDateString()}</div>
                </div>
                <button class="btn-primary" onclick="applyForJob('${job.id}')">Apply Now</button>
            </div>
        `).join('');
    });
}

// Apply for a job
async function applyForJob(jobId) {
    const userId = localStorage.getItem('currentUserId');
    
    try {
        // Get user data
        const userSnapshot = await db.ref(`users/${userId}`).once('value');
        const user = userSnapshot.val();
        
        // Get job data
        const jobSnapshot = await db.ref(`jobs/${jobId}`).once('value');
        const job = jobSnapshot.val();
        
        // Check if already applied
        const appsSnapshot = await db.ref('applications')
            .orderByChild('studentId')
            .equalTo(userId)
            .once('value');
        
        if (appsSnapshot.exists()) {
            const apps = Object.values(appsSnapshot.val());
            if (apps.some(app => app.jobId === jobId)) {
                alert('You have already applied for this position!');
                return;
            }
        }
        
        // Create application
        const newAppRef = db.ref('applications').push();
        await newAppRef.set({
            id: newAppRef.key,
            studentId: userId,
            studentName: user.name,
            studentEmail: user.email,
            jobId: jobId,
            jobTitle: job.title,
            providerId: job.providerId,
            appliedAt: new Date().toISOString()
        });
        
        // Update user's jobs applied count
        await db.ref(`users/${userId}/jobsApplied`).set((user.jobsApplied || 0) + 1);
        
        alert('Application submitted successfully!');
    } catch (error) {
        console.error('Application error:', error);
        alert('An error occurred. Please try again.');
    }
}

// ========================================
// Job Provider Dashboard Functions
// ========================================

// Load job provider data
async function loadJobProviderData() {
    const user = await checkAuth();
    if (!user || user.role !== 'job-provider') return;
    
    // Update header
    document.getElementById('provider-name').textContent = user.name;
    
    // Load posted jobs
    loadPostedJobs(user.id);
    
    // Load enrolled students
    loadEnrolledStudents(user.id);
}

// Post a new job
async function postJob(event) {
    event.preventDefault();
    
    const userId = localStorage.getItem('currentUserId');
    const userSnapshot = await db.ref(`users/${userId}`).once('value');
    const user = userSnapshot.val();
    
    const title = document.getElementById('job-title').value;
    const type = document.getElementById('job-type').value;
    const description = document.getElementById('job-description').value;
    const skills = document.getElementById('job-skills').value;
    const pay = document.getElementById('job-pay').value;
    
    try {
        const newJobRef = db.ref('jobs').push();
        await newJobRef.set({
            id: newJobRef.key,
            providerId: userId,
            providerName: user.name,
            title,
            type,
            description,
            skills,
            pay,
            postedAt: new Date().toISOString()
        });
        
        // Reset form
        event.target.reset();
        
        alert('Job posted successfully!');
    } catch (error) {
        console.error('Post job error:', error);
        alert('An error occurred. Please try again.');
    }
}

// Load posted jobs (REAL-TIME)
function loadPostedJobs(providerId) {
    const jobsList = document.getElementById('posted-jobs-list');
    
    db.ref('jobs').orderByChild('providerId').equalTo(providerId).on('value', (snapshot) => {
        const jobs = snapshot.val();
        
        if (!jobs) {
            jobsList.innerHTML = `
                <div class="alert alert-info">
                    You haven't posted any jobs yet. Use the form above to post your first job!
                </div>
            `;
            return;
        }
        
        const jobsArray = Object.values(jobs);
        
        jobsList.innerHTML = jobsArray.map(job => `
            <div class="posted-job-card">
                <div class="posted-job-header">
                    <div>
                        <h3 class="job-title">${job.title}</h3>
                        <span class="job-type">${job.type}</span>
                    </div>
                    <button class="delete-btn" onclick="deleteJob('${job.id}')">Delete</button>
                </div>
                <p class="job-description">${job.description}</p>
                <div class="job-details">
                    <div class="job-detail-item">💰 ${job.pay}</div>
                    <div class="job-detail-item">🎯 ${job.skills}</div>
                    <div class="job-detail-item">📅 ${new Date(job.postedAt).toLocaleDateString()}</div>
                </div>
            </div>
        `).join('');
    });
}

// Delete a job
async function deleteJob(jobId) {
    if (!confirm('Are you sure you want to delete this job posting?')) return;
    
    try {
        await db.ref(`jobs/${jobId}`).remove();
        
        // Also remove related applications
        const appsSnapshot = await db.ref('applications')
            .orderByChild('jobId')
            .equalTo(jobId)
            .once('value');
        
        if (appsSnapshot.exists()) {
            const updates = {};
            Object.keys(appsSnapshot.val()).forEach(key => {
                updates[`applications/${key}`] = null;
            });
            await db.ref().update(updates);
        }
        
        alert('Job deleted successfully!');
    } catch (error) {
        console.error('Delete job error:', error);
        alert('An error occurred. Please try again.');
    }
}

// Load enrolled students (REAL-TIME)
async function loadEnrolledStudents(providerId) {
    const studentsList = document.getElementById('enrolled-students-list');
    
    // Get provider's job IDs
    const jobsSnapshot = await db.ref('jobs')
        .orderByChild('providerId')
        .equalTo(providerId)
        .once('value');
    
    if (!jobsSnapshot.exists()) {
        studentsList.innerHTML = `
            <div class="alert alert-info">
                Post a job first to see student applications.
            </div>
        `;
        return;
    }
    
    const providerJobIds = Object.keys(jobsSnapshot.val());
    
    // Listen for real-time application updates
    db.ref('applications').on('value', (snapshot) => {
        const applications = snapshot.val();
        
        if (!applications) {
            studentsList.innerHTML = `
                <div class="alert alert-info">
                    No student applications yet. Students will appear here when they apply to your jobs.
                </div>
            `;
            return;
        }
        
        const relevantApps = Object.values(applications).filter(app => 
            providerJobIds.includes(app.jobId)
        );
        
        if (relevantApps.length === 0) {
            studentsList.innerHTML = `
                <div class="alert alert-info">
                    No student applications yet. Students will appear here when they apply to your jobs.
                </div>
            `;
            return;
        }
        
        studentsList.innerHTML = relevantApps.map(app => `
            <div class="student-card">
                <div class="student-info">
                    <div class="student-avatar">👤</div>
                    <div class="student-details">
                        <h4>${app.studentName}</h4>
                        <p>${app.studentEmail}</p>
                    </div>
                </div>
                <div class="student-meta">
                    <p><strong>Applied for:</strong> ${app.jobTitle}</p>
                    <p><strong>Applied on:</strong> ${new Date(app.appliedAt).toLocaleDateString()}</p>
                </div>
            </div>
        `).join('');
    });
}

// ========================================
// Initialize on page load
// ========================================

document.addEventListener('DOMContentLoaded', () => {
    const currentPage = window.location.pathname;
    
    if (currentPage.includes('student-dashboard.html')) {
        loadStudentData();
    } else if (currentPage.includes('job-provider-dashboard.html')) {
        loadJobProviderData();
    }
});
```

**Step 5: Update Your HTML Files**

Replace the script reference from:
```html
<script src="script.js"></script>
```

To:
```html
<script src="script-firebase.js"></script>
```

**That's it!** Your app now has REAL-TIME global data synchronization!

---

### Option 2: Using Supabase (Alternative)

If you prefer PostgreSQL over Firebase:

1. Go to https://supabase.com/
2. Create a new project
3. Get your API keys
4. Use Supabase JavaScript client library
5. Similar implementation to Firebase

---

## SECURITY NOTES

**For Production:**

1. **Never store plain passwords** - use proper authentication:
   - Firebase Authentication
   - Bcrypt for password hashing
   
2. **Add Firebase Security Rules:**
```json
{
  "rules": {
    "users": {
      "$uid": {
        ".read": "$uid === auth.uid",
        ".write": "$uid === auth.uid"
      }
    },
    "jobs": {
      ".read": true,
      "$jobId": {
        ".write": "data.child('providerId').val() === auth.uid"
      }
    },
    "applications": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

3. **Add email verification**
4. **Add password reset functionality**
5. **Validate all inputs server-side**

---

## DEPLOYMENT

### Deploy to Vercel:

1. Create a GitHub repository
2. Push all your files
3. Go to https://vercel.com/
4. Import your repository
5. Deploy!

Your site will be live at: `your-project.vercel.app`

---

## COMPLETE FILE LIST

Make sure you have:
- ✅ index.html
- ✅ student-dashboard.html
- ✅ job-provider-dashboard.html
- ✅ styles.css (dark theme)
- ✅ script-firebase.js (with global sync)

All working together with Firebase for real-time global data sync!
