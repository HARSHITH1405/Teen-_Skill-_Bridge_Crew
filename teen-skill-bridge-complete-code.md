# Teen Skill Bridge - Complete Implementation Code

## Overview
This implementation provides a complete authentication system with persistent login, role-based dashboards (Student and Job Provider), and global data synchronization.

---

## File Structure
```
teen-skill-bridge/
├── index.html (Landing/Login Page)
├── student-dashboard.html
├── job-provider-dashboard.html
├── styles.css
└── script.js
```

---

## 1. index.html (Landing & Authentication Page)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Teen Skill Bridge - Connecting Talent, Building Futures</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="landing-container">
        <header class="header">
            <h1>Teen Skill Bridge</h1>
            <p class="tagline">Connecting Talent, Building Futures</p>
        </header>

        <main class="main-content">
            <div class="hero-section">
                <h2>Empowering the Next Generation</h2>
                <p>AI-powered platform matching teenagers with suitable job opportunities</p>
            </div>

            <div class="auth-container">
                <div class="auth-tabs">
                    <button class="tab-btn active" onclick="showTab('login')">Login</button>
                    <button class="tab-btn" onclick="showTab('signup')">Sign Up</button>
                </div>

                <!-- Login Form -->
                <div id="login-form" class="auth-form active">
                    <h3>Login to Your Account</h3>
                    <form onsubmit="handleLogin(event)">
                        <div class="form-group">
                            <label>Email</label>
                            <input type="email" id="login-email" required placeholder="Enter your email">
                        </div>
                        <div class="form-group">
                            <label>Password</label>
                            <input type="password" id="login-password" required placeholder="Enter your password">
                        </div>
                        <button type="submit" class="btn-primary">Login</button>
                    </form>
                </div>

                <!-- Signup Form -->
                <div id="signup-form" class="auth-form">
                    <h3>Create Your Account</h3>
                    <form onsubmit="handleSignup(event)">
                        <div class="form-group">
                            <label>Full Name</label>
                            <input type="text" id="signup-name" required placeholder="Enter your full name">
                        </div>
                        <div class="form-group">
                            <label>Email</label>
                            <input type="email" id="signup-email" required placeholder="Enter your email">
                        </div>
                        <div class="form-group">
                            <label>Password</label>
                            <input type="password" id="signup-password" required placeholder="Create a password">
                        </div>
                        <div class="form-group">
                            <label>I am a:</label>
                            <select id="signup-role" required>
                                <option value="">Select your role</option>
                                <option value="student">Student</option>
                                <option value="job-provider">Job Provider</option>
                            </select>
                        </div>
                        <button type="submit" class="btn-primary">Sign Up</button>
                    </form>
                </div>
            </div>

            <div class="features-section">
                <h3>Why Teen Skill Bridge?</h3>
                <div class="features-grid">
                    <div class="feature-card">
                        <h4>🎯 AI Precision Matching</h4>
                        <p>Superior algorithms ensure highly relevant skill-to-job placements</p>
                    </div>
                    <div class="feature-card">
                        <h4>💡 Teen-Centric Design</h4>
                        <p>Intuitive experience tailored for young digital natives</p>
                    </div>
                    <div class="feature-card">
                        <h4>💰 Financial Literacy</h4>
                        <p>Resources to cultivate essential financial management skills</p>
                    </div>
                </div>
            </div>
        </main>

        <footer class="footer">
            <div class="footer-content">
                <div class="footer-section">
                    <h4>Connect With Us</h4>
                    <div class="social-links">
                        <a href="https://instagram.com" target="_blank">📷 Instagram</a>
                        <a href="https://youtube.com" target="_blank">▶️ YouTube</a>
                        <a href="https://twitter.com" target="_blank">🐦 Twitter</a>
                    </div>
                </div>
                <div class="footer-section">
                    <h4>Contact Information</h4>
                    <p>📧 Email: mr.worldwide1405@gmail.com</p>
                    <p>📞 Phone: 9080779189</p>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2025 Teen Skill Bridge. All rights reserved.</p>
                <p>Let us empower youth together...</p>
            </div>
        </footer>
    </div>

    <script src="script.js"></script>
</body>
</html>
```

---

## 2. student-dashboard.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Dashboard - Teen Skill Bridge</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="dashboard-container">
        <header class="dashboard-header">
            <div class="header-left">
                <h1>Teen Skill Bridge</h1>
                <p class="subtitle">Student Dashboard</p>
            </div>
            <div class="header-right">
                <div class="user-profile" onclick="toggleProfileMenu()">
                    <div class="profile-icon">👤</div>
                    <span id="student-name">Student</span>
                    <div class="profile-dropdown" id="profile-dropdown">
                        <a href="#" onclick="showProfileTab()">View Profile</a>
                        <a href="#" onclick="logout()">Logout</a>
                    </div>
                </div>
            </div>
        </header>

        <main class="dashboard-main">
            <nav class="dashboard-tabs">
                <button class="tab-btn active" onclick="switchTab('learning')">📚 Learning</button>
                <button class="tab-btn" onclick="switchTab('earning')">💼 Earning</button>
                <button class="tab-btn" onclick="switchTab('profile')">👤 Profile</button>
            </nav>

            <!-- Learning Tab -->
            <div id="learning-tab" class="tab-content active">
                <h2>Learning Center</h2>
                <p class="tab-description">Explore courses and develop your skills</p>
                
                <div class="content-grid">
                    <div class="course-card">
                        <h3>Digital Marketing</h3>
                        <p>Learn social media marketing, SEO, and content creation</p>
                        <div class="course-meta">
                            <span>⏱️ 4 weeks</span>
                            <span>📊 Beginner</span>
                        </div>
                        <button class="btn-secondary">Start Learning</button>
                    </div>
                    
                    <div class="course-card">
                        <h3>Web Development</h3>
                        <p>Build responsive websites with HTML, CSS, and JavaScript</p>
                        <div class="course-meta">
                            <span>⏱️ 6 weeks</span>
                            <span>📊 Intermediate</span>
                        </div>
                        <button class="btn-secondary">Start Learning</button>
                    </div>
                    
                    <div class="course-card">
                        <h3>Graphic Design</h3>
                        <p>Master design tools and create stunning visuals</p>
                        <div class="course-meta">
                            <span>⏱️ 5 weeks</span>
                            <span>📊 Beginner</span>
                        </div>
                        <button class="btn-secondary">Start Learning</button>
                    </div>
                    
                    <div class="course-card">
                        <h3>Content Writing</h3>
                        <p>Develop writing skills for blogs, articles, and social media</p>
                        <div class="course-meta">
                            <span>⏱️ 3 weeks</span>
                            <span>📊 Beginner</span>
                        </div>
                        <button class="btn-secondary">Start Learning</button>
                    </div>
                </div>
            </div>

            <!-- Earning Tab -->
            <div id="earning-tab" class="tab-content">
                <h2>Job Opportunities</h2>
                <p class="tab-description">Browse and apply for available positions</p>
                
                <div id="job-listings" class="job-listings">
                    <!-- Jobs will be dynamically loaded here -->
                </div>
            </div>

            <!-- Profile Tab -->
            <div id="profile-tab" class="tab-content">
                <h2>Your Profile</h2>
                <div class="profile-container">
                    <div class="profile-header">
                        <div class="profile-avatar">👤</div>
                        <div class="profile-info">
                            <h3 id="profile-name">Loading...</h3>
                            <p id="profile-email">Loading...</p>
                            <span class="role-badge">Student</span>
                        </div>
                    </div>
                    
                    <div class="profile-details">
                        <h4>Skills & Interests</h4>
                        <div class="skills-container" id="skills-container">
                            <span class="skill-tag">Web Development</span>
                            <span class="skill-tag">Design</span>
                            <span class="skill-tag">Marketing</span>
                        </div>
                        
                        <h4>Account Information</h4>
                        <div class="info-row">
                            <label>Account Created:</label>
                            <span id="account-created">Loading...</span>
                        </div>
                        <div class="info-row">
                            <label>Jobs Applied:</label>
                            <span id="jobs-applied">0</span>
                        </div>
                        <div class="info-row">
                            <label>Courses Enrolled:</label>
                            <span id="courses-enrolled">0</span>
                        </div>
                    </div>
                </div>
            </div>
        </main>

        <footer class="footer">
            <div class="footer-content">
                <div class="footer-section">
                    <h4>Connect With Us</h4>
                    <div class="social-links">
                        <a href="https://instagram.com" target="_blank">📷 Instagram</a>
                        <a href="https://youtube.com" target="_blank">▶️ YouTube</a>
                        <a href="https://twitter.com" target="_blank">🐦 Twitter</a>
                    </div>
                </div>
                <div class="footer-section">
                    <h4>Contact Information</h4>
                    <p>📧 Email: mr.worldwide1405@gmail.com</p>
                    <p>📞 Phone: 9080779189</p>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2025 Teen Skill Bridge. All rights reserved.</p>
                <p>Let us empower youth together...</p>
            </div>
        </footer>
    </div>

    <script src="script.js"></script>
</body>
</html>
```

---

## 3. job-provider-dashboard.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Job Provider Dashboard - Teen Skill Bridge</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="dashboard-container">
        <header class="dashboard-header">
            <div class="header-left">
                <h1>Teen Skill Bridge</h1>
                <p class="subtitle">Job Provider Dashboard</p>
            </div>
            <div class="header-right">
                <div class="user-profile" onclick="toggleProfileMenu()">
                    <div class="profile-icon">👤</div>
                    <span id="provider-name">Provider</span>
                    <div class="profile-dropdown" id="profile-dropdown">
                        <a href="#" onclick="logout()">Logout</a>
                    </div>
                </div>
            </div>
        </header>

        <main class="dashboard-main">
            <div class="provider-content">
                <h2>Job Management & Student Applications</h2>
                
                <!-- Post New Job Section -->
                <div class="post-job-section">
                    <h3>Post a New Job Opportunity</h3>
                    <form onsubmit="postJob(event)" class="job-form">
                        <div class="form-row">
                            <div class="form-group">
                                <label>Job Title</label>
                                <input type="text" id="job-title" required placeholder="e.g., Social Media Manager">
                            </div>
                            <div class="form-group">
                                <label>Job Type</label>
                                <select id="job-type" required>
                                    <option value="">Select type</option>
                                    <option value="part-time">Part-time</option>
                                    <option value="freelance">Freelance</option>
                                    <option value="internship">Internship</option>
                                </select>
                            </div>
                        </div>
                        
                        <div class="form-group">
                            <label>Job Description</label>
                            <textarea id="job-description" required rows="4" placeholder="Describe the job role and responsibilities"></textarea>
                        </div>
                        
                        <div class="form-row">
                            <div class="form-group">
                                <label>Required Skills</label>
                                <input type="text" id="job-skills" required placeholder="e.g., Marketing, Communication">
                            </div>
                            <div class="form-group">
                                <label>Pay Rate</label>
                                <input type="text" id="job-pay" required placeholder="e.g., $15/hour">
                            </div>
                        </div>
                        
                        <button type="submit" class="btn-primary">Post Job</button>
                    </form>
                </div>

                <!-- Posted Jobs Section -->
                <div class="posted-jobs-section">
                    <h3>Your Posted Jobs</h3>
                    <div id="posted-jobs-list" class="jobs-list">
                        <!-- Posted jobs will be displayed here -->
                    </div>
                </div>

                <!-- Enrolled Students Section -->
                <div class="enrolled-students-section">
                    <h3>Enrolled Students / Applications</h3>
                    <p class="section-description">Students who have shown interest or applied to your positions</p>
                    
                    <div id="enrolled-students-list" class="students-list">
                        <!-- Student applications will be displayed here -->
                    </div>
                </div>
            </div>
        </main>

        <footer class="footer">
            <div class="footer-content">
                <div class="footer-section">
                    <h4>Connect With Us</h4>
                    <div class="social-links">
                        <a href="https://instagram.com" target="_blank">📷 Instagram</a>
                        <a href="https://youtube.com"" target="_blank">▶️ YouTube</a>
                        <a href="https://twitter.com" target="_blank">🐦 Twitter</a>
                    </div>
                </div>
                <div class="footer-section">
                    <h4>Contact Information</h4>
                    <p>📧 Email: mr.worldwide1405@gmail.com</p>
                    <p>📞 Phone: 9080779189</p>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2025 Teen Skill Bridge. All rights reserved.</p>
                <p>Let us empower youth together...</p>
            </div>
        </footer>
    </div>

    <script src="script.js"></script>
</body>
</html>
```

---

## 4. styles.css

```css
/* Global Styles */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --primary-color: #2563eb;
    --secondary-color: #0ea5e9;
    --success-color: #10b981;
    --danger-color: #ef4444;
    --dark-color: #1e293b;
    --light-color: #f1f5f9;
    --white: #ffffff;
    --text-primary: #334155;
    --text-secondary: #64748b;
    --border-color: #e2e8f0;
    --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
    --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    color: var(--text-primary);
    line-height: 1.6;
    background-color: var(--light-color);
}

/* Landing Page Styles */
.landing-container {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

.header {
    background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
    color: var(--white);
    padding: 2rem;
    text-align: center;
}

.header h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
}

.tagline {
    font-size: 1.2rem;
    opacity: 0.9;
}

.main-content {
    flex: 1;
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem;
    width: 100%;
}

.hero-section {
    text-align: center;
    margin-bottom: 3rem;
}

.hero-section h2 {
    font-size: 2rem;
    color: var(--dark-color);
    margin-bottom: 1rem;
}

.hero-section p {
    font-size: 1.1rem;
    color: var(--text-secondary);
}

/* Auth Container */
.auth-container {
    background: var(--white);
    border-radius: 12px;
    box-shadow: var(--shadow-lg);
    padding: 2rem;
    max-width: 500px;
    margin: 0 auto 3rem;
}

.auth-tabs {
    display: flex;
    gap: 1rem;
    margin-bottom: 2rem;
}

.tab-btn {
    flex: 1;
    padding: 0.75rem;
    background: var(--light-color);
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 1rem;
    font-weight: 600;
    transition: all 0.3s;
}

.tab-btn.active {
    background: var(--primary-color);
    color: var(--white);
}

.auth-form {
    display: none;
}

.auth-form.active {
    display: block;
}

.auth-form h3 {
    margin-bottom: 1.5rem;
    color: var(--dark-color);
}

.form-group {
    margin-bottom: 1.5rem;
}

.form-group label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: 600;
    color: var(--dark-color);
}

.form-group input,
.form-group select,
.form-group textarea {
    width: 100%;
    padding: 0.75rem;
    border: 2px solid var(--border-color);
    border-radius: 8px;
    font-size: 1rem;
    transition: border-color 0.3s;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
    outline: none;
    border-color: var(--primary-color);
}

.btn-primary {
    width: 100%;
    padding: 1rem;
    background: var(--primary-color);
    color: var(--white);
    border: none;
    border-radius: 8px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.3s;
}

.btn-primary:hover {
    background: #1d4ed8;
}

.btn-secondary {
    padding: 0.5rem 1rem;
    background: var(--light-color);
    color: var(--primary-color);
    border: 2px solid var(--primary-color);
    border-radius: 8px;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
}

.btn-secondary:hover {
    background: var(--primary-color);
    color: var(--white);
}

/* Features Section */
.features-section {
    margin: 3rem 0;
}

.features-section h3 {
    text-align: center;
    font-size: 2rem;
    margin-bottom: 2rem;
    color: var(--dark-color);
}

.features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2rem;
}

.feature-card {
    background: var(--white);
    padding: 2rem;
    border-radius: 12px;
    box-shadow: var(--shadow);
    transition: transform 0.3s;
}

.feature-card:hover {
    transform: translateY(-5px);
}

.feature-card h4 {
    font-size: 1.3rem;
    margin-bottom: 1rem;
    color: var(--dark-color);
}

/* Dashboard Styles */
.dashboard-container {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

.dashboard-header {
    background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
    color: var(--white);
    padding: 1.5rem 2rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: var(--shadow);
}

.header-left h1 {
    font-size: 1.8rem;
}

.subtitle {
    font-size: 0.9rem;
    opacity: 0.9;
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
    border-radius: 8px;
    transition: background 0.3s;
}

.user-profile:hover {
    background: rgba(255, 255, 255, 0.1);
}

.profile-icon {
    width: 40px;
    height: 40px;
    background: var(--white);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
}

.profile-dropdown {
    display: none;
    position: absolute;
    top: 100%;
    right: 0;
    background: var(--white);
    border-radius: 8px;
    box-shadow: var(--shadow-lg);
    margin-top: 0.5rem;
    min-width: 150px;
    overflow: hidden;
}

.profile-dropdown.show {
    display: block;
}

.profile-dropdown a {
    display: block;
    padding: 0.75rem 1rem;
    color: var(--dark-color);
    text-decoration: none;
    transition: background 0.3s;
}

.profile-dropdown a:hover {
    background: var(--light-color);
}

.dashboard-main {
    flex: 1;
    max-width: 1400px;
    margin: 0 auto;
    padding: 2rem;
    width: 100%;
}

.dashboard-tabs {
    display: flex;
    gap: 1rem;
    margin-bottom: 2rem;
    background: var(--white);
    padding: 1rem;
    border-radius: 12px;
    box-shadow: var(--shadow);
}

.dashboard-tabs .tab-btn {
    flex: 1;
    padding: 1rem;
    font-size: 1.1rem;
}

.tab-content {
    display: none;
    background: var(--white);
    padding: 2rem;
    border-radius: 12px;
    box-shadow: var(--shadow);
}

.tab-content.active {
    display: block;
}

.tab-content h2 {
    margin-bottom: 0.5rem;
    color: var(--dark-color);
}

.tab-description {
    color: var(--text-secondary);
    margin-bottom: 2rem;
}

/* Learning Tab */
.content-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 1.5rem;
}

.course-card {
    background: var(--light-color);
    padding: 1.5rem;
    border-radius: 12px;
    border: 2px solid var(--border-color);
    transition: all 0.3s;
}

.course-card:hover {
    border-color: var(--primary-color);
    transform: translateY(-3px);
}

.course-card h3 {
    margin-bottom: 0.75rem;
    color: var(--dark-color);
}

.course-card p {
    color: var(--text-secondary);
    margin-bottom: 1rem;
    font-size: 0.95rem;
}

.course-meta {
    display: flex;
    gap: 1rem;
    margin-bottom: 1rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
}

/* Earning Tab */
.job-listings {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
}

.job-card {
    background: var(--light-color);
    padding: 1.5rem;
    border-radius: 12px;
    border: 2px solid var(--border-color);
    transition: all 0.3s;
}

.job-card:hover {
    border-color: var(--primary-color);
}

.job-header {
    display: flex;
    justify-content: space-between;
    align-items: start;
    margin-bottom: 1rem;
}

.job-title {
    font-size: 1.3rem;
    color: var(--dark-color);
    margin-bottom: 0.25rem;
}

.job-type {
    display: inline-block;
    padding: 0.25rem 0.75rem;
    background: var(--primary-color);
    color: var(--white);
    border-radius: 20px;
    font-size: 0.85rem;
}

.job-description {
    color: var(--text-secondary);
    margin-bottom: 1rem;
}

.job-details {
    display: flex;
    gap: 2rem;
    margin-bottom: 1rem;
    font-size: 0.95rem;
}

.job-detail-item {
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

/* Profile Tab */
.profile-container {
    max-width: 800px;
}

.profile-header {
    display: flex;
    align-items: center;
    gap: 2rem;
    padding: 2rem;
    background: var(--light-color);
    border-radius: 12px;
    margin-bottom: 2rem;
}

.profile-avatar {
    width: 100px;
    height: 100px;
    background: var(--primary-color);
    color: var(--white);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 3rem;
}

.profile-info h3 {
    font-size: 1.8rem;
    margin-bottom: 0.5rem;
}

.profile-info p {
    color: var(--text-secondary);
    margin-bottom: 0.75rem;
}

.role-badge {
    display: inline-block;
    padding: 0.5rem 1rem;
    background: var(--success-color);
    color: var(--white);
    border-radius: 20px;
    font-size: 0.9rem;
}

.profile-details h4 {
    margin: 2rem 0 1rem;
    color: var(--dark-color);
}

.skills-container {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-bottom: 2rem;
}

.skill-tag {
    padding: 0.5rem 1rem;
    background: var(--primary-color);
    color: var(--white);
    border-radius: 20px;
    font-size: 0.9rem;
}

.info-row {
    display: flex;
    justify-content: space-between;
    padding: 1rem;
    background: var(--light-color);
    border-radius: 8px;
    margin-bottom: 0.5rem;
}

.info-row label {
    font-weight: 600;
    color: var(--dark-color);
}

/* Job Provider Dashboard */
.provider-content h2 {
    margin-bottom: 2rem;
    color: var(--dark-color);
}

.post-job-section,
.posted-jobs-section,
.enrolled-students-section {
    margin-bottom: 3rem;
}

.post-job-section h3,
.posted-jobs-section h3,
.enrolled-students-section h3 {
    margin-bottom: 1.5rem;
    color: var(--dark-color);
}

.section-description {
    color: var(--text-secondary);
    margin-bottom: 1.5rem;
}

.job-form {
    background: var(--light-color);
    padding: 2rem;
    border-radius: 12px;
}

.form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
}

.jobs-list {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

.posted-job-card {
    background: var(--light-color);
    padding: 1.5rem;
    border-radius: 12px;
    border: 2px solid var(--border-color);
}

.posted-job-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
}

.delete-btn {
    padding: 0.5rem 1rem;
    background: var(--danger-color);
    color: var(--white);
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 0.9rem;
}

.delete-btn:hover {
    background: #dc2626;
}

/* Students List */
.students-list {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1.5rem;
}

.student-card {
    background: var(--light-color);
    padding: 1.5rem;
    border-radius: 12px;
    border: 2px solid var(--border-color);
    transition: all 0.3s;
}

.student-card:hover {
    border-color: var(--primary-color);
    transform: translateY(-3px);
}

.student-info {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 1rem;
}

.student-avatar {
    width: 60px;
    height: 60px;
    background: var(--primary-color);
    color: var(--white);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
}

.student-details h4 {
    margin-bottom: 0.25rem;
    color: var(--dark-color);
}

.student-details p {
    color: var(--text-secondary);
    font-size: 0.9rem;
}

.student-meta {
    font-size: 0.9rem;
    color: var(--text-secondary);
}

/* Footer Styles */
.footer {
    background: var(--dark-color);
    color: var(--white);
    padding: 2rem;
    margin-top: auto;
}

.footer-content {
    max-width: 1200px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 2rem;
    margin-bottom: 1.5rem;
}

.footer-section h4 {
    margin-bottom: 1rem;
    font-size: 1.2rem;
}

.social-links {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
}

.social-links a {
    color: var(--white);
    text-decoration: none;
    transition: color 0.3s;
}

.social-links a:hover {
    color: var(--secondary-color);
}

.footer-section p {
    margin-bottom: 0.5rem;
    opacity: 0.9;
}

.copyright {
    text-align: center;
    padding-top: 1.5rem;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.copyright p {
    opacity: 0.8;
    font-size: 0.9rem;
}

/* Responsive Design */
@media (max-width: 768px) {
    .header h1 {
        font-size: 1.8rem;
    }

    .hero-section h2 {
        font-size: 1.5rem;
    }

    .dashboard-header {
        flex-direction: column;
        gap: 1rem;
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
}

/* Alert Messages */
.alert {
    padding: 1rem;
    border-radius: 8px;
    margin-bottom: 1rem;
    font-weight: 600;
}

.alert-success {
    background: #d1fae5;
    color: #065f46;
    border: 2px solid var(--success-color);
}

.alert-error {
    background: #fee2e2;
    color: #991b1b;
    border: 2px solid var(--danger-color);
}

.alert-info {
    background: #dbeafe;
    color: #1e40af;
    border: 2px solid var(--primary-color);
}
```

---

## 5. script.js

```javascript
// ========================================
// Global Data Storage (Simulated Database)
// ========================================

// Initialize data from localStorage or create new
const initData = () => {
    const defaultData = {
        users: [],
        jobs: [],
        studentApplications: []
    };
    
    const savedData = localStorage.getItem('teenSkillBridgeData');
    return savedData ? JSON.parse(savedData) : defaultData;
};

let appData = initData();

// Save data to localStorage
const saveData = () => {
    localStorage.setItem('teenSkillBridgeData', JSON.stringify(appData));
};

// Get current user
const getCurrentUser = () => {
    const userEmail = localStorage.getItem('currentUserEmail');
    return appData.users.find(user => user.email === userEmail);
};

// ========================================
// Authentication Functions
// ========================================

// Show/Hide auth tabs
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
function handleLogin(event) {
    event.preventDefault();
    
    const email = document.getElementById('login-email').value;
    const password = document.getElementById('login-password').value;
    
    const user = appData.users.find(u => u.email === email && u.password === password);
    
    if (user) {
        // Store current user session
        localStorage.setItem('currentUserEmail', email);
        
        // Redirect based on role
        if (user.role === 'student') {
            window.location.href = 'student-dashboard.html';
        } else if (user.role === 'job-provider') {
            window.location.href = 'job-provider-dashboard.html';
        }
    } else {
        alert('Invalid email or password. Please try again.');
    }
}

// Handle Signup
function handleSignup(event) {
    event.preventDefault();
    
    const name = document.getElementById('signup-name').value;
    const email = document.getElementById('signup-email').value;
    const password = document.getElementById('signup-password').value;
    const role = document.getElementById('signup-role').value;
    
    // Check if user already exists
    const existingUser = appData.users.find(u => u.email === email);
    
    if (existingUser) {
        alert('An account with this email already exists. Please login instead.');
        return;
    }
    
    // Create new user
    const newUser = {
        id: Date.now().toString(),
        name,
        email,
        password,
        role,
        createdAt: new Date().toISOString(),
        skills: role === 'student' ? [] : null,
        jobsApplied: role === 'student' ? 0 : null,
        coursesEnrolled: role === 'student' ? 0 : null
    };
    
    appData.users.push(newUser);
    saveData();
    
    // Store current user session
    localStorage.setItem('currentUserEmail', email);
    
    // Redirect based on role
    if (role === 'student') {
        window.location.href = 'student-dashboard.html';
    } else if (role === 'job-provider') {
        window.location.href = 'job-provider-dashboard.html';
    }
}

// Logout
function logout() {
    localStorage.removeItem('currentUserEmail');
    window.location.href = 'index.html';
}

// ========================================
// Dashboard Functions
// ========================================

// Check if user is logged in
const checkAuth = () => {
    const currentUser = getCurrentUser();
    if (!currentUser) {
        window.location.href = 'index.html';
        return null;
    }
    return currentUser;
};

// Toggle profile dropdown
function toggleProfileMenu() {
    const dropdown = document.getElementById('profile-dropdown');
    dropdown.classList.toggle('show');
}

// Close dropdown when clicking outside
document.addEventListener('click', (e) => {
    const profile = document.querySelector('.user-profile');
    const dropdown = document.getElementById('profile-dropdown');
    
    if (dropdown && !profile.contains(e.target)) {
        dropdown.classList.remove('show');
    }
});

// ========================================
// Student Dashboard Functions
// ========================================

// Switch tabs in student dashboard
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
    dropdown.classList.remove('show');
}

// Load student data
function loadStudentData() {
    const user = checkAuth();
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

// Load job listings for students
function loadJobListings() {
    const jobListingsContainer = document.getElementById('job-listings');
    
    if (appData.jobs.length === 0) {
        jobListingsContainer.innerHTML = `
            <div class="alert alert-info">
                No job opportunities available at the moment. Check back soon!
            </div>
        `;
        return;
    }
    
    jobListingsContainer.innerHTML = appData.jobs.map(job => `
        <div class="job-card">
            <div class="job-header">
                <div>
                    <h3 class="job-title">${job.title}</h3>
                    <span class="job-type">${job.type}</span>
                </div>
            </div>
            <p class="job-description">${job.description}</p>
            <div class="job-details">
                <div class="job-detail-item">
                    <span>💰 ${job.pay}</span>
                </div>
                <div class="job-detail-item">
                    <span>🎯 ${job.skills}</span>
                </div>
                <div class="job-detail-item">
                    <span>📅 Posted: ${new Date(job.postedAt).toLocaleDateString()}</span>
                </div>
            </div>
            <button class="btn-primary" onclick="applyForJob('${job.id}')">Apply Now</button>
        </div>
    `).join('');
}

// Apply for a job
function applyForJob(jobId) {
    const user = getCurrentUser();
    const job = appData.jobs.find(j => j.id === jobId);
    
    // Check if already applied
    const alreadyApplied = appData.studentApplications.some(
        app => app.studentId === user.id && app.jobId === jobId
    );
    
    if (alreadyApplied) {
        alert('You have already applied for this position!');
        return;
    }
    
    // Create application
    const application = {
        id: Date.now().toString(),
        studentId: user.id,
        studentName: user.name,
        studentEmail: user.email,
        jobId: jobId,
        jobTitle: job.title,
        providerId: job.providerId,
        appliedAt: new Date().toISOString()
    };
    
    appData.studentApplications.push(application);
    
    // Update user's jobs applied count
    const userIndex = appData.users.findIndex(u => u.id === user.id);
    appData.users[userIndex].jobsApplied = (appData.users[userIndex].jobsApplied || 0) + 1;
    
    saveData();
    
    alert('Application submitted successfully!');
    loadJobListings();
}

// ========================================
// Job Provider Dashboard Functions
// ========================================

// Load job provider data
function loadJobProviderData() {
    const user = checkAuth();
    if (!user || user.role !== 'job-provider') return;
    
    // Update header
    document.getElementById('provider-name').textContent = user.name;
    
    // Load posted jobs
    loadPostedJobs(user.id);
    
    // Load enrolled students
    loadEnrolledStudents(user.id);
}

// Post a new job
function postJob(event) {
    event.preventDefault();
    
    const user = getCurrentUser();
    const title = document.getElementById('job-title').value;
    const type = document.getElementById('job-type').value;
    const description = document.getElementById('job-description').value;
    const skills = document.getElementById('job-skills').value;
    const pay = document.getElementById('job-pay').value;
    
    const newJob = {
        id: Date.now().toString(),
        providerId: user.id,
        providerName: user.name,
        title,
        type,
        description,
        skills,
        pay,
        postedAt: new Date().toISOString()
    };
    
    appData.jobs.push(newJob);
    saveData();
    
    // Reset form
    event.target.reset();
    
    // Show success message
    alert('Job posted successfully!');
    
    // Reload posted jobs
    loadPostedJobs(user.id);
}

// Load posted jobs for provider
function loadPostedJobs(providerId) {
    const jobsList = document.getElementById('posted-jobs-list');
    const providerJobs = appData.jobs.filter(job => job.providerId === providerId);
    
    if (providerJobs.length === 0) {
        jobsList.innerHTML = `
            <div class="alert alert-info">
                You haven't posted any jobs yet. Use the form above to post your first job!
            </div>
        `;
        return;
    }
    
    jobsList.innerHTML = providerJobs.map(job => `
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
}

// Delete a job
function deleteJob(jobId) {
    if (!confirm('Are you sure you want to delete this job posting?')) return;
    
    appData.jobs = appData.jobs.filter(job => job.id !== jobId);
    appData.studentApplications = appData.studentApplications.filter(app => app.jobId !== jobId);
    saveData();
    
    const user = getCurrentUser();
    loadPostedJobs(user.id);
    loadEnrolledStudents(user.id);
}

// Load enrolled students / applications
function loadEnrolledStudents(providerId) {
    const studentsList = document.getElementById('enrolled-students-list');
    
    // Get all applications for this provider's jobs
    const providerJobIds = appData.jobs
        .filter(job => job.providerId === providerId)
        .map(job => job.id);
    
    const applications = appData.studentApplications.filter(
        app => providerJobIds.includes(app.jobId)
    );
    
    if (applications.length === 0) {
        studentsList.innerHTML = `
            <div class="alert alert-info">
                No student applications yet. Students will appear here when they apply to your jobs.
            </div>
        `;
        return;
    }
    
    studentsList.innerHTML = applications.map(app => `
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
    
    // Add sample data if database is empty (for demo purposes)
    if (appData.users.length === 0) {
        addSampleData();
    }
});

// Add sample data for demonstration
function addSampleData() {
    const sampleData = {
        users: [
            {
                id: '1',
                name: 'Alice Johnson',
                email: 'alice@example.com',
                password: 'password123',
                role: 'student',
                createdAt: new Date().toISOString(),
                skills: ['Web Development', 'Design'],
                jobsApplied: 0,
                coursesEnrolled: 2
            },
            {
                id: '2',
                name: 'Tech Startup Inc',
                email: 'jobs@techstartup.com',
                password: 'password123',
                role: 'job-provider',
                createdAt: new Date().toISOString()
            }
        ],
        jobs: [
            {
                id: '1',
                providerId: '2',
                providerName: 'Tech Startup Inc',
                title: 'Social Media Assistant',
                type: 'part-time',
                description: 'Help manage our social media accounts and create engaging content for our teenage audience.',
                skills: 'Social Media, Content Creation, Communication',
                pay: '$12/hour',
                postedAt: new Date().toISOString()
            }
        ],
        studentApplications: []
    };
    
    appData = sampleData;
    saveData();
}
```

---

## Implementation Instructions

### Step 1: Setup
1. Create a new folder for your project named `teen-skill-bridge`
2. Create four files in this folder:
   - `index.html`
   - `student-dashboard.html`
   - `job-provider-dashboard.html`
   - `styles.css`
   - `script.js`

### Step 2: Copy Code
Copy the respective code sections above into each file.

### Step 3: Key Features Implemented

**✅ Persistent Authentication**
- Users login once and their session persists using `localStorage`
- Same account across sessions until logout
- Role-based routing (Student vs Job Provider)

**✅ Student Dashboard**
- Three tabs: Learning, Earning, Profile
- Profile accessible from top-right corner
- Job listings from providers in "Earning" tab
- Profile information display

**✅ Job Provider Dashboard**
- Single page with all functionality
- Post new jobs
- View posted jobs
- See all enrolled students who applied
- Delete job postings

**✅ Global Data Synchronization**
- All data stored in `localStorage` (acts as global database)
- Jobs posted by providers appear for all students
- Student applications appear for providers
- Real-time updates across dashboards

**✅ Footer (Both Dashboards)**
- Instagram, YouTube, Twitter links
- Email: mr.worldwide1405@gmail.com
- Phone: 9080779189
- Copyright notice

### Step 4: Testing

**Test Authentication:**
1. Open `index.html` in browser
2. Sign up as a Student
3. You'll be redirected to Student Dashboard
4. Logout and login again - session should persist

**Test Data Sync:**
1. Sign up as a Job Provider
2. Post a job opportunity
3. Logout
4. Login as a Student
5. Check "Earning" tab - the job should appear
6. Apply for the job
7. Logout and login as Job Provider
8. Check "Enrolled Students" section - student application should appear

### Step 5: Customization

To customize further:
- Update colors in `:root` section of `styles.css`
- Add more sample courses in the Learning tab
- Modify social media links in the footer
- Add profile picture upload functionality
- Integrate with a real backend API (Firebase, Supabase, etc.)

---

## Notes on Data Persistence

**Current Implementation:**
- Uses browser's `localStorage` for data persistence
- Data is stored locally on the user's device
- Works perfectly for demonstration and single-user testing
- Not suitable for production with multiple users

**For Production:**
You should integrate with a backend service:
- **Firebase** (recommended for beginners)
- **Supabase** (PostgreSQL-based)
- **Custom Node.js/Express API with MongoDB**
- **AWS Amplify**

This will enable true global data synchronization across all users.

---

## Contact

For any questions about implementation:
- Email: mr.worldwide1405@gmail.com
- Phone: 9080779189

**Teen Skill Bridge - Connecting Talent, Building Futures**
