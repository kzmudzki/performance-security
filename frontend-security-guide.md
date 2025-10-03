# Frontend Security: A Comprehensive Guide

## Table of Contents

1. [Introduction](#introduction)
2. [General Security Principles](#general-security-principles)
3. [Authentication & Authorization](#authentication--authorization)
4. [Cross-Site Scripting (XSS) Prevention](#cross-site-scripting-xss-prevention)
5. [Cross-Site Request Forgery (CSRF) Prevention](#cross-site-request-forgery-csrf-prevention)
6. [Other Common Threats & Defenses](#other-common-threats--defenses)
7. [Framework-Specific Security Practices](#framework-specific-security-practices)
8. [Security Tools & Monitoring](#security-tools--monitoring)
9. [Best Practices Checklist](#best-practices-checklist)
10. [Conclusion](#conclusion)

---

## Introduction

### Why Security Matters in Frontend Development

Frontend security is critical because client-side applications are the first line of defense against malicious attacks. Unlike backend systems that operate in controlled environments, frontend code runs in browsers controlled by users, making it inherently more vulnerable. Security breaches can lead to:

- **Data Theft**: Sensitive user information can be stolen through XSS attacks
- **Account Takeover**: Malicious actors can gain unauthorized access to user accounts
- **Financial Loss**: Security incidents can result in significant financial and reputational damage
- **Compliance Violations**: Poor security can lead to regulatory penalties (GDPR, CCPA, etc.)
- **User Trust Erosion**: Security breaches damage user confidence and brand reputation

### Common Attack Vectors

Understanding common attack vectors is essential for building secure applications:

#### Cross-Site Scripting (XSS)

Malicious scripts injected into web pages that execute in users' browsers.

```javascript
// Example of vulnerable code
document.getElementById('output').innerHTML = userInput; // Dangerous!

// Malicious input: <script>alert('XSS')</script>
```

#### Cross-Site Request Forgery (CSRF)

Unauthorized commands transmitted from a user that the web application trusts.

```html
<!-- Malicious form on attacker's site -->
<form
	action="https://bank.com/transfer"
	method="POST">
	<input
		type="hidden"
		name="amount"
		value="1000" />
	<input
		type="hidden"
		name="to"
		value="attacker-account" />
</form>
<script>
	document.forms[0].submit();
</script>
```

#### Clickjacking

Tricking users into clicking on something different from what they perceive.

```html
<!-- Invisible iframe overlay -->
<iframe
	src="https://victim-site.com/delete-account"
	style="opacity: 0; position: absolute; top: 0; left: 0;"></iframe>
```

#### Supply Chain Attacks

Compromising dependencies or third-party libraries to inject malicious code.

```bash
# Example: Malicious package with similar name
npm install expresss  # Note the extra 's' - typosquatting
```

### OWASP Top 10 Overview

The OWASP Top 10 identifies the most critical web application security risks:

1. **Broken Access Control**: Improper enforcement of user permissions
2. **Cryptographic Failures**: Weak encryption or exposed sensitive data
3. **Injection**: Including XSS, SQL injection, and command injection
4. **Insecure Design**: Fundamental security design flaws
5. **Security Misconfiguration**: Improper security settings
6. **Vulnerable Components**: Using components with known vulnerabilities
7. **Authentication Failures**: Weak authentication mechanisms
8. **Software Integrity Failures**: Including supply chain attacks
9. **Logging Failures**: Insufficient logging and monitoring
10. **Server-Side Request Forgery (SSRF)**: Improper validation of URLs

---

## General Security Principles

### Principle of Least Privilege

Grant users and code only the minimum permissions necessary to function.

#### Implementation Examples

```javascript
// ❌ Bad: Overly permissive permissions
const user = {
	id: 1,
	name: 'John',
	email: 'john@example.com',
	isAdmin: true,
	canDeleteUsers: true,
	canModifySystem: true,
	// ... too many permissions
};

// ✅ Good: Minimal necessary permissions
const user = {
	id: 1,
	name: 'John',
	email: 'john@example.com',
	permissions: ['read:profile', 'update:own-profile'],
};

// Permission checking function
const hasPermission = (user, action, resource) => {
	return user.permissions.includes(`${action}:${resource}`);
};
```

#### Role-Based Access Control (RBAC)

```javascript
const roles = {
	user: ['read:profile', 'update:own-profile'],
	moderator: ['read:profile', 'update:own-profile', 'moderate:comments'],
	admin: ['read:profile', 'update:own-profile', 'moderate:comments', 'manage:users'],
};

const checkAccess = (userRole, requiredPermission) => {
	return roles[userRole]?.includes(requiredPermission) || false;
};
```

### Input Validation & Sanitization

Always validate and sanitize user input on both client and server sides.

#### Client-Side Validation

```javascript
// Input validation utility
class InputValidator {
	static validateEmail(email) {
		const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
		return emailRegex.test(email);
	}

	static validatePassword(password) {
		// At least 8 characters, 1 uppercase, 1 lowercase, 1 number
		const passwordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)[a-zA-Z\d@$!%*?&]{8,}$/;
		return passwordRegex.test(password);
	}

	static sanitizeInput(input) {
		return input
			.replace(/[<>]/g, '') // Remove potential HTML tags
			.trim()
			.substring(0, 1000); // Limit length
	}
}

// Usage example
const handleFormSubmit = (formData) => {
	const email = formData.email;
	const password = formData.password;

	if (!InputValidator.validateEmail(email)) {
		throw new Error('Invalid email format');
	}

	if (!InputValidator.validatePassword(password)) {
		throw new Error('Password does not meet requirements');
	}

	// Proceed with sanitized data
	const sanitizedData = {
		email: InputValidator.sanitizeInput(email),
		password: password, // Don't sanitize passwords, just validate
	};
};
```

#### HTML Sanitization

```javascript
import DOMPurify from 'dompurify';

// Safe HTML rendering
const renderUserContent = (htmlContent) => {
	const cleanHTML = DOMPurify.sanitize(htmlContent, {
		ALLOWED_TAGS: ['p', 'br', 'strong', 'em', 'ul', 'ol', 'li'],
		ALLOWED_ATTR: [],
	});

	return cleanHTML;
};

// Usage
const userGeneratedHTML = '<p>Hello <script>alert("XSS")</script></p>';
const safeHTML = renderUserContent(userGeneratedHTML);
// Result: '<p>Hello </p>'
```

### Secure Data Storage on the Client

Choose appropriate storage mechanisms based on security requirements.

#### Storage Comparison

| Storage Type       | Security | Persistence  | Capacity | Use Case                  |
| ------------------ | -------- | ------------ | -------- | ------------------------- |
| Cookies (HttpOnly) | High     | Configurable | 4KB      | Authentication tokens     |
| localStorage       | Low      | Permanent    | 5-10MB   | Non-sensitive preferences |
| sessionStorage     | Medium   | Session only | 5-10MB   | Temporary data            |
| IndexedDB          | Low      | Permanent    | Large    | Offline data cache        |

#### Secure Cookie Configuration

```javascript
// Server-side cookie setting (Express.js example)
app.post('/login', (req, res) => {
	// After successful authentication
	const token = generateJWT(user);

	res.cookie('authToken', token, {
		httpOnly: true, // Prevents XSS access
		secure: true, // HTTPS only
		sameSite: 'strict', // CSRF protection
		maxAge: 3600000, // 1 hour
		path: '/',
	});

	res.json({ success: true });
});
```

#### Client-Side Storage Best Practices

```javascript
// Secure storage utility
class SecureStorage {
	// For non-sensitive data only
	static setItem(key, value, expiry = null) {
		const item = {
			value: value,
			expiry: expiry ? Date.now() + expiry : null,
		};

		try {
			localStorage.setItem(key, JSON.stringify(item));
		} catch (error) {
			console.error('Storage failed:', error);
		}
	}

	static getItem(key) {
		try {
			const item = JSON.parse(localStorage.getItem(key));

			if (!item) return null;

			// Check expiry
			if (item.expiry && Date.now() > item.expiry) {
				localStorage.removeItem(key);
				return null;
			}

			return item.value;
		} catch (error) {
			console.error('Storage retrieval failed:', error);
			return null;
		}
	}

	// Never store sensitive data in localStorage
	static storeSensitiveData(data) {
		throw new Error('Sensitive data should not be stored in localStorage');
	}
}

// Usage
SecureStorage.setItem('userPreferences', { theme: 'dark' }, 86400000); // 24 hours
const preferences = SecureStorage.getItem('userPreferences');
```

### HTTPS, TLS, and Secure Communication

Ensure all communication is encrypted and secure.

#### Enforcing HTTPS

```javascript
// Redirect HTTP to HTTPS
const enforceHTTPS = (req, res, next) => {
	if (!req.secure && req.get('x-forwarded-proto') !== 'https') {
		return res.redirect(301, `https://${req.get('host')}${req.url}`);
	}
	next();
};

// HTTP Strict Transport Security (HSTS)
app.use((req, res, next) => {
	res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
	next();
});
```

#### Secure API Communication

```javascript
// Secure API client
class SecureAPIClient {
	constructor(baseURL) {
		this.baseURL = baseURL;
		this.defaultHeaders = {
			'Content-Type': 'application/json',
			'X-Requested-With': 'XMLHttpRequest', // CSRF protection
		};
	}

	async request(endpoint, options = {}) {
		const url = `${this.baseURL}${endpoint}`;

		const config = {
			...options,
			headers: {
				...this.defaultHeaders,
				...options.headers,
			},
			credentials: 'include', // Include cookies
			mode: 'cors',
		};

		// Add CSRF token if available
		const csrfToken = this.getCSRFToken();
		if (csrfToken) {
			config.headers['X-CSRF-Token'] = csrfToken;
		}

		try {
			const response = await fetch(url, config);

			if (!response.ok) {
				throw new Error(`HTTP ${response.status}: ${response.statusText}`);
			}

			return await response.json();
		} catch (error) {
			console.error('API request failed:', error);
			throw error;
		}
	}

	getCSRFToken() {
		// Get CSRF token from meta tag or cookie
		const metaTag = document.querySelector('meta[name="csrf-token"]');
		return metaTag ? metaTag.getAttribute('content') : null;
	}
}
```

---

## Authentication & Authorization

### JWT vs Sessions

Understanding the trade-offs between different authentication mechanisms.

#### JWT (JSON Web Tokens)

**Advantages:**

- Stateless
- Can contain user information
- Works well with microservices
- No server-side storage required

**Disadvantages:**

- Cannot be revoked easily
- Larger payload size
- Vulnerable if not stored securely

```javascript
// JWT implementation example
import jwt from 'jsonwebtoken';

// Creating JWT
const createToken = (user) => {
	const payload = {
		userId: user.id,
		email: user.email,
		role: user.role,
	};

	return jwt.sign(payload, process.env.JWT_SECRET, {
		expiresIn: '15m',
		issuer: 'your-app',
		audience: 'your-app-users',
	});
};

// Verifying JWT
const verifyToken = (token) => {
	try {
		return jwt.verify(token, process.env.JWT_SECRET);
	} catch (error) {
		throw new Error('Invalid token');
	}
};
```

#### Session-Based Authentication

**Advantages:**

- Can be revoked immediately
- Server controls session lifecycle
- Smaller client-side footprint

**Disadvantages:**

- Requires server-side storage
- Scaling challenges
- CSRF vulnerability

```javascript
// Session-based authentication
import session from 'express-session';
import MongoStore from 'connect-mongo';

app.use(
	session({
		secret: process.env.SESSION_SECRET,
		resave: false,
		saveUninitialized: false,
		store: MongoStore.create({
			mongoUrl: process.env.MONGODB_URI,
		}),
		cookie: {
			secure: process.env.NODE_ENV === 'production',
			httpOnly: true,
			maxAge: 1000 * 60 * 60 * 24, // 24 hours
		},
	})
);
```

### Storing Tokens Securely

Best practices for token storage in different scenarios.

#### Secure Token Storage Strategies

```javascript
// Token management utility
class TokenManager {
	// Store in HttpOnly cookie (recommended for web apps)
	static storeInCookie(token, options = {}) {
		// This would be done server-side
		const cookieOptions = {
			httpOnly: true,
			secure: true,
			sameSite: 'strict',
			maxAge: 900000, // 15 minutes
			...options,
		};

		// Server sets cookie
		res.cookie('accessToken', token, cookieOptions);
	}

	// For SPAs that need client-side access (less secure)
	static storeInMemory(token) {
		// Store in closure or class property
		this.accessToken = token;

		// Clear on page unload
		window.addEventListener('beforeunload', () => {
			this.accessToken = null;
		});
	}

	// Never do this for sensitive tokens
	static dontStoreInLocalStorage(token) {
		// ❌ Vulnerable to XSS
		// localStorage.setItem('token', token);
		throw new Error('Do not store sensitive tokens in localStorage');
	}
}
```

#### Token Refresh Strategy

```javascript
class AuthService {
	constructor() {
		this.accessToken = null;
		this.refreshToken = null;
		this.tokenRefreshTimer = null;
	}

	async login(credentials) {
		const response = await fetch('/api/login', {
			method: 'POST',
			headers: { 'Content-Type': 'application/json' },
			body: JSON.stringify(credentials),
			credentials: 'include', // Include cookies
		});

		if (response.ok) {
			const data = await response.json();
			this.scheduleTokenRefresh(data.expiresIn);
			return data;
		}

		throw new Error('Login failed');
	}

	scheduleTokenRefresh(expiresIn) {
		// Refresh token 5 minutes before expiry
		const refreshTime = (expiresIn - 300) * 1000;

		this.tokenRefreshTimer = setTimeout(() => {
			this.refreshAccessToken();
		}, refreshTime);
	}

	async refreshAccessToken() {
		try {
			const response = await fetch('/api/refresh', {
				method: 'POST',
				credentials: 'include',
			});

			if (response.ok) {
				const data = await response.json();
				this.scheduleTokenRefresh(data.expiresIn);
			} else {
				// Refresh failed, redirect to login
				this.logout();
			}
		} catch (error) {
			console.error('Token refresh failed:', error);
			this.logout();
		}
	}

	logout() {
		if (this.tokenRefreshTimer) {
			clearTimeout(this.tokenRefreshTimer);
		}

		// Clear tokens and redirect
		fetch('/api/logout', {
			method: 'POST',
			credentials: 'include',
		}).finally(() => {
			window.location.href = '/login';
		});
	}
}
```

### Role-Based Access Control (RBAC)

Implementing fine-grained access control.

```javascript
// RBAC implementation
class RBACManager {
	constructor() {
		this.roles = new Map();
		this.permissions = new Map();
		this.userRoles = new Map();
	}

	// Define roles and permissions
	defineRole(roleName, permissions) {
		this.roles.set(roleName, new Set(permissions));
	}

	definePermission(permissionName, description) {
		this.permissions.set(permissionName, description);
	}

	// Assign roles to users
	assignRole(userId, roleName) {
		if (!this.userRoles.has(userId)) {
			this.userRoles.set(userId, new Set());
		}
		this.userRoles.get(userId).add(roleName);
	}

	// Check if user has permission
	hasPermission(userId, permission) {
		const userRoles = this.userRoles.get(userId);
		if (!userRoles) return false;

		for (const role of userRoles) {
			const rolePermissions = this.roles.get(role);
			if (rolePermissions && rolePermissions.has(permission)) {
				return true;
			}
		}

		return false;
	}

	// Middleware for route protection
	requirePermission(permission) {
		return (req, res, next) => {
			const userId = req.user?.id;

			if (!userId || !this.hasPermission(userId, permission)) {
				return res.status(403).json({ error: 'Insufficient permissions' });
			}

			next();
		};
	}
}

// Usage example
const rbac = new RBACManager();

// Define permissions
rbac.definePermission('read:posts', 'Read blog posts');
rbac.definePermission('write:posts', 'Create and edit blog posts');
rbac.definePermission('delete:posts', 'Delete blog posts');
rbac.definePermission('manage:users', 'Manage user accounts');

// Define roles
rbac.defineRole('reader', ['read:posts']);
rbac.defineRole('author', ['read:posts', 'write:posts']);
rbac.defineRole('editor', ['read:posts', 'write:posts', 'delete:posts']);
rbac.defineRole('admin', ['read:posts', 'write:posts', 'delete:posts', 'manage:users']);

// Assign roles
rbac.assignRole('user123', 'author');

// Use in routes
app.get('/admin/users', rbac.requirePermission('manage:users'), (req, res) => {
	// Only admins can access this route
});
```

---

## Cross-Site Scripting (XSS) Prevention

### Understanding XSS Types

#### Stored XSS

Malicious script stored on the server and served to users.

```javascript
// Vulnerable code example
app.post('/comment', (req, res) => {
	const comment = req.body.comment; // User input

	// ❌ Dangerous: Storing unsanitized input
	database.saveComment({
		text: comment, // Could contain <script>alert('XSS')</script>
		userId: req.user.id,
	});
});

// When displaying comments
app.get('/comments', (req, res) => {
	const comments = database.getComments();

	// ❌ Dangerous: Rendering unsanitized content
	const html = comments.map((c) => `<div>${c.text}</div>`).join('');
	res.send(html);
});
```

#### Reflected XSS

Malicious script reflected from user input in the response.

```javascript
// Vulnerable search endpoint
app.get('/search', (req, res) => {
	const query = req.query.q;

	// ❌ Dangerous: Reflecting user input without escaping
	res.send(`<h1>Search results for: ${query}</h1>`);
	// URL: /search?q=<script>alert('XSS')</script>
});
```

#### DOM-based XSS

Client-side script modifies the DOM with untrusted data.

```javascript
// Vulnerable client-side code
const urlParams = new URLSearchParams(window.location.search);
const userInput = urlParams.get('name');

// ❌ Dangerous: Using innerHTML with user input
document.getElementById('welcome').innerHTML = `Hello ${userInput}!`;
```

### Escaping Output

Always escape user-generated content before rendering.

```javascript
// HTML escaping utility
class HTMLEscaper {
	static escape(text) {
		const div = document.createElement('div');
		div.textContent = text;
		return div.innerHTML;
	}

	static escapeAttribute(text) {
		return text
			.replace(/&/g, '&amp;')
			.replace(/</g, '&lt;')
			.replace(/>/g, '&gt;')
			.replace(/"/g, '&quot;')
			.replace(/'/g, '&#x27;')
			.replace(/\//g, '&#x2F;');
	}

	// For JavaScript context
	static escapeJS(text) {
		return text
			.replace(/\\/g, '\\\\')
			.replace(/'/g, "\\'")
			.replace(/"/g, '\\"')
			.replace(/\n/g, '\\n')
			.replace(/\r/g, '\\r')
			.replace(/\t/g, '\\t');
	}
}

// Safe rendering
const renderComment = (comment) => {
	const escapedText = HTMLEscaper.escape(comment.text);
	const escapedAuthor = HTMLEscaper.escape(comment.author);

	return `
    <div class="comment">
      <strong>${escapedAuthor}</strong>
      <p>${escapedText}</p>
    </div>
  `;
};
```

### Content Security Policy (CSP)

CSP helps prevent XSS by controlling resource loading.

```javascript
// CSP middleware
const cspMiddleware = (req, res, next) => {
	res.setHeader(
		'Content-Security-Policy',
		[
			"default-src 'self'",
			"script-src 'self' 'unsafe-inline' https://trusted-cdn.com",
			"style-src 'self' 'unsafe-inline' https://fonts.googleapis.com",
			"img-src 'self' data: https:",
			"font-src 'self' https://fonts.gstatic.com",
			"connect-src 'self' https://api.example.com",
			"frame-ancestors 'none'",
			"base-uri 'self'",
			"form-action 'self'",
		].join('; ')
	);

	next();
};

app.use(cspMiddleware);
```

#### CSP with Nonces

```javascript
// Generate nonce for inline scripts
const crypto = require('crypto');

const generateNonce = () => {
	return crypto.randomBytes(16).toString('base64');
};

app.use((req, res, next) => {
	res.locals.nonce = generateNonce();

	res.setHeader('Content-Security-Policy', `script-src 'self' 'nonce-${res.locals.nonce}'; object-src 'none';`);

	next();
});

// In template
// <script nonce="<%= nonce %>">
//   // Inline script allowed with nonce
// </script>
```

### Sanitization Libraries

Using DOMPurify for safe HTML rendering.

```javascript
import DOMPurify from 'dompurify';

// Comprehensive sanitization
class ContentSanitizer {
	static sanitizeHTML(dirty, options = {}) {
		const defaultConfig = {
			ALLOWED_TAGS: [
				'p',
				'br',
				'strong',
				'em',
				'u',
				'ol',
				'ul',
				'li',
				'h1',
				'h2',
				'h3',
				'h4',
				'h5',
				'h6',
				'blockquote',
				'a',
				'img',
			],
			ALLOWED_ATTR: ['href', 'src', 'alt', 'title', 'class'],
			ALLOWED_URI_REGEXP: /^(?:(?:(?:f|ht)tps?|mailto|tel|callto|cid|xmpp):|[^a-z]|[a-z+.\-]+(?:[^a-z+.\-:]|$))/i,
		};

		const config = { ...defaultConfig, ...options };
		return DOMPurify.sanitize(dirty, config);
	}

	static sanitizeForEditor(dirty) {
		return this.sanitizeHTML(dirty, {
			ALLOWED_TAGS: ['p', 'br', 'strong', 'em', 'u', 'ol', 'ul', 'li', 'h1', 'h2', 'h3', 'blockquote', 'a'],
			ALLOWED_ATTR: ['href', 'title'],
		});
	}

	static sanitizeForComments(dirty) {
		return this.sanitizeHTML(dirty, {
			ALLOWED_TAGS: ['p', 'br', 'strong', 'em'],
			ALLOWED_ATTR: [],
		});
	}
}

// Usage in React component
const SafeHTMLRenderer = ({ htmlContent, type = 'default' }) => {
	const sanitizedHTML = useMemo(() => {
		switch (type) {
			case 'editor':
				return ContentSanitizer.sanitizeForEditor(htmlContent);
			case 'comment':
				return ContentSanitizer.sanitizeForComments(htmlContent);
			default:
				return ContentSanitizer.sanitizeHTML(htmlContent);
		}
	}, [htmlContent, type]);

	return <div dangerouslySetInnerHTML={{ __html: sanitizedHTML }} />;
};
```

---

## Cross-Site Request Forgery (CSRF) Prevention

### How CSRF Works

CSRF attacks trick users into performing unintended actions on applications where they're authenticated.

```html
<!-- Malicious website -->
<form
	action="https://bank.com/transfer"
	method="POST"
	id="maliciousForm">
	<input
		type="hidden"
		name="amount"
		value="1000" />
	<input
		type="hidden"
		name="to"
		value="attacker-account" />
</form>

<script>
	// Auto-submit when page loads
	document.getElementById('maliciousForm').submit();
</script>
```

### Synchronizer Token Pattern

Generate and validate CSRF tokens for state-changing operations.

```javascript
// CSRF token generation and validation
const crypto = require('crypto');

class CSRFProtection {
	constructor() {
		this.tokens = new Map(); // In production, use Redis or database
	}

	generateToken(sessionId) {
		const token = crypto.randomBytes(32).toString('hex');
		this.tokens.set(sessionId, token);

		// Set expiration
		setTimeout(() => {
			this.tokens.delete(sessionId);
		}, 3600000); // 1 hour

		return token;
	}

	validateToken(sessionId, token) {
		const storedToken = this.tokens.get(sessionId);
		return storedToken && storedToken === token;
	}

	// Middleware to add CSRF token to forms
	middleware() {
		return (req, res, next) => {
			if (req.method === 'GET') {
				const token = this.generateToken(req.sessionID);
				res.locals.csrfToken = token;

				// Add to meta tag for AJAX requests
				res.locals.csrfMeta = `<meta name="csrf-token" content="${token}">`;
			} else if (['POST', 'PUT', 'DELETE', 'PATCH'].includes(req.method)) {
				const token = req.body._csrf || req.headers['x-csrf-token'];

				if (!this.validateToken(req.sessionID, token)) {
					return res.status(403).json({ error: 'Invalid CSRF token' });
				}
			}

			next();
		};
	}
}

// Usage
const csrfProtection = new CSRFProtection();
app.use(csrfProtection.middleware());
```

### Double Submit Cookie Pattern

```javascript
// Double submit cookie implementation
class DoubleSubmitCSRF {
	static generateToken() {
		return crypto.randomBytes(32).toString('hex');
	}

	static middleware() {
		return (req, res, next) => {
			if (req.method === 'GET') {
				const token = this.generateToken();

				// Set cookie
				res.cookie('csrf-token', token, {
					httpOnly: false, // Needs to be accessible to JavaScript
					secure: true,
					sameSite: 'strict',
					maxAge: 3600000,
				});

				res.locals.csrfToken = token;
			} else if (['POST', 'PUT', 'DELETE', 'PATCH'].includes(req.method)) {
				const cookieToken = req.cookies['csrf-token'];
				const headerToken = req.headers['x-csrf-token'] || req.body._csrf;

				if (!cookieToken || !headerToken || cookieToken !== headerToken) {
					return res.status(403).json({ error: 'CSRF token mismatch' });
				}
			}

			next();
		};
	}
}
```

### SameSite Cookie Attribute

Modern browsers support SameSite cookies for CSRF protection.

```javascript
// SameSite cookie configuration
app.use(
	session({
		secret: process.env.SESSION_SECRET,
		cookie: {
			sameSite: 'strict', // or 'lax' for less strict
			secure: true, // HTTPS only
			httpOnly: true,
		},
	})
);

// Understanding SameSite values:
// - 'strict': Never sent with cross-site requests
// - 'lax': Sent with top-level navigation (links)
// - 'none': Always sent (requires Secure flag)
```

### Framework-Specific CSRF Protection

#### Express.js with csurf

```javascript
const csrf = require('csurf');

// Setup CSRF protection
const csrfProtection = csrf({
	cookie: {
		httpOnly: true,
		secure: process.env.NODE_ENV === 'production',
		sameSite: 'strict',
	},
});

app.use(csrfProtection);

// Make token available to templates
app.use((req, res, next) => {
	res.locals.csrfToken = req.csrfToken();
	next();
});
```

#### Client-Side CSRF Token Handling

```javascript
// CSRF token utility for AJAX requests
class CSRFTokenManager {
	static getToken() {
		// Try to get from meta tag first
		const metaTag = document.querySelector('meta[name="csrf-token"]');
		if (metaTag) {
			return metaTag.getAttribute('content');
		}

		// Fallback to cookie
		return this.getCookieValue('csrf-token');
	}

	static getCookieValue(name) {
		const value = `; ${document.cookie}`;
		const parts = value.split(`; ${name}=`);
		if (parts.length === 2) {
			return parts.pop().split(';').shift();
		}
		return null;
	}

	static setupAjaxCSRF() {
		// Setup for jQuery
		if (window.jQuery) {
			$.ajaxSetup({
				beforeSend: function (xhr, settings) {
					if (!/^(GET|HEAD|OPTIONS|TRACE)$/i.test(settings.type) && !this.crossDomain) {
						xhr.setRequestHeader('X-CSRF-Token', CSRFTokenManager.getToken());
					}
				},
			});
		}

		// Setup for fetch
		const originalFetch = window.fetch;
		window.fetch = function (url, options = {}) {
			if (options.method && !['GET', 'HEAD', 'OPTIONS', 'TRACE'].includes(options.method.toUpperCase())) {
				options.headers = {
					...options.headers,
					'X-CSRF-Token': CSRFTokenManager.getToken(),
				};
			}

			return originalFetch(url, options);
		};
	}
}

// Initialize CSRF protection
document.addEventListener('DOMContentLoaded', () => {
	CSRFTokenManager.setupAjaxCSRF();
});
```

---

## Other Common Threats & Defenses

### Clickjacking Prevention

Protect against UI redressing attacks.

#### X-Frame-Options Header

```javascript
// Prevent framing
app.use((req, res, next) => {
	res.setHeader('X-Frame-Options', 'DENY');
	// or 'SAMEORIGIN' to allow same-origin framing
	// or 'ALLOW-FROM https://trusted-site.com'
	next();
});
```

#### Content Security Policy frame-ancestors

```javascript
// More flexible than X-Frame-Options
app.use((req, res, next) => {
	res.setHeader('Content-Security-Policy', "frame-ancestors 'none'");
	// or "frame-ancestors 'self'" for same-origin
	// or "frame-ancestors 'self' https://trusted-site.com"
	next();
});
```

#### Client-Side Clickjacking Detection

```javascript
// Frame-busting script (defense in depth)
class ClickjackingProtection {
	static init() {
		// Check if page is framed
		if (window.top !== window.self) {
			// Page is in a frame
			this.handleFraming();
		}

		// Monitor for dynamic framing
		this.monitorFraming();
	}

	static handleFraming() {
		// Option 1: Break out of frame
		window.top.location = window.self.location;

		// Option 2: Hide content and show warning
		document.body.style.display = 'none';
		alert('This page cannot be displayed in a frame for security reasons.');
	}

	static monitorFraming() {
		// Periodically check framing status
		setInterval(() => {
			if (window.top !== window.self) {
				this.handleFraming();
			}
		}, 1000);
	}
}

// Initialize protection
ClickjackingProtection.init();
```

### CORS Misconfigurations

Secure Cross-Origin Resource Sharing setup.

#### Secure CORS Configuration

```javascript
const cors = require('cors');

// ❌ Dangerous: Allow all origins
app.use(
	cors({
		origin: '*',
		credentials: true,
	})
);

// ✅ Secure: Whitelist specific origins
const allowedOrigins = ['https://myapp.com', 'https://www.myapp.com', 'https://admin.myapp.com'];

app.use(
	cors({
		origin: function (origin, callback) {
			// Allow requests with no origin (mobile apps, etc.)
			if (!origin) return callback(null, true);

			if (allowedOrigins.includes(origin)) {
				callback(null, true);
			} else {
				callback(new Error('Not allowed by CORS'));
			}
		},
		credentials: true,
		methods: ['GET', 'POST', 'PUT', 'DELETE'],
		allowedHeaders: ['Content-Type', 'Authorization', 'X-CSRF-Token'],
		maxAge: 86400, // 24 hours
	})
);
```

#### Dynamic CORS Configuration

```javascript
// Environment-based CORS
const getCORSOrigins = () => {
	switch (process.env.NODE_ENV) {
		case 'development':
			return ['http://localhost:3000', 'http://localhost:3001'];
		case 'staging':
			return ['https://staging.myapp.com'];
		case 'production':
			return ['https://myapp.com', 'https://www.myapp.com'];
		default:
			return [];
	}
};

app.use(
	cors({
		origin: getCORSOrigins(),
		credentials: true,
	})
);
```

### Dependency Risks

Managing third-party package security.

#### Automated Vulnerability Scanning

```bash
# npm audit
npm audit
npm audit fix

# Using Snyk
npm install -g snyk
snyk test
snyk monitor

# Using yarn
yarn audit
yarn audit --level high
```

#### Package.json Security Configuration

```json
{
	"scripts": {
		"audit": "npm audit",
		"audit:fix": "npm audit fix",
		"security:check": "snyk test",
		"security:monitor": "snyk monitor"
	},
	"devDependencies": {
		"audit-ci": "^6.6.1"
	}
}
```

#### Dependency Validation

```javascript
// Validate critical dependencies at startup
const validateDependencies = () => {
	const criticalPackages = ['express', 'helmet', 'bcrypt', 'jsonwebtoken'];

	criticalPackages.forEach((pkg) => {
		try {
			const packageInfo = require(`${pkg}/package.json`);
			console.log(`${pkg}: ${packageInfo.version}`);

			// Check for known vulnerable versions
			if (isVulnerableVersion(pkg, packageInfo.version)) {
				console.error(`WARNING: ${pkg}@${packageInfo.version} has known vulnerabilities`);
				process.exit(1);
			}
		} catch (error) {
			console.error(`Critical dependency ${pkg} not found`);
			process.exit(1);
		}
	});
};

const isVulnerableVersion = (packageName, version) => {
	// Implement version checking logic
	// This could integrate with vulnerability databases
	return false;
};

// Run validation on startup
validateDependencies();
```

### Supply Chain Attacks

Protecting against compromised dependencies.

#### Package Integrity Verification

```javascript
// Subresource Integrity for CDN resources
const generateSRIHash = (content) => {
	const crypto = require('crypto');
	const hash = crypto.createHash('sha384').update(content).digest('base64');
	return `sha384-${hash}`;
};

// Use in HTML templates
// <script src="https://cdn.example.com/library.js"
//         integrity="sha384-hash-here"
//         crossorigin="anonymous"></script>
```

#### Lock File Management

```bash
# Always commit lock files
git add package-lock.json  # npm
git add yarn.lock         # yarn

# Verify integrity
npm ci                    # Use in CI/CD
yarn install --frozen-lockfile
```

#### Private Package Registry

```javascript
// .npmrc configuration
registry=https://your-private-registry.com/
//your-private-registry.com/:_authToken=${NPM_TOKEN}

# Scope-specific registries
@yourcompany:registry=https://your-private-registry.com/
```

---

## Framework-Specific Security Practices

### React Security

#### Safe Rendering Practices

```javascript
// ❌ Dangerous: Using dangerouslySetInnerHTML without sanitization
const UnsafeComponent = ({ userContent }) => {
	return <div dangerouslySetInnerHTML={{ __html: userContent }} />;
};

// ✅ Safe: Sanitized HTML rendering
import DOMPurify from 'dompurify';

const SafeHTMLComponent = ({ userContent }) => {
	const sanitizedHTML = useMemo(() => {
		return DOMPurify.sanitize(userContent);
	}, [userContent]);

	return <div dangerouslySetInnerHTML={{ __html: sanitizedHTML }} />;
};

// ✅ Better: Use text content when possible
const TextComponent = ({ userContent }) => {
	return <div>{userContent}</div>; // Automatically escaped
};
```

#### Secure Hooks Implementation

```javascript
// Secure authentication hook
const useAuth = () => {
	const [user, setUser] = useState(null);
	const [loading, setLoading] = useState(true);

	useEffect(() => {
		// Validate token on mount
		validateAuthToken()
			.then((userData) => setUser(userData))
			.catch(() => setUser(null))
			.finally(() => setLoading(false));
	}, []);

	const login = useCallback(async (credentials) => {
		try {
			const response = await fetch('/api/login', {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify(credentials),
				credentials: 'include',
			});

			if (response.ok) {
				const userData = await response.json();
				setUser(userData);
				return userData;
			}

			throw new Error('Login failed');
		} catch (error) {
			console.error('Login error:', error);
			throw error;
		}
	}, []);

	const logout = useCallback(async () => {
		try {
			await fetch('/api/logout', {
				method: 'POST',
				credentials: 'include',
			});
		} finally {
			setUser(null);
		}
	}, []);

	return { user, loading, login, logout };
};
```

#### Avoiding eval and Dynamic Code Execution

```javascript
// ❌ Dangerous: Using eval
const executeUserCode = (userCode) => {
	eval(userCode); // Never do this!
};

// ❌ Dangerous: Function constructor
const createFunction = (userCode) => {
	return new Function(userCode); // Also dangerous
};

// ✅ Safe: Use a whitelist approach for dynamic behavior
const SafeDynamicComponent = ({ componentType, props }) => {
	const allowedComponents = {
		text: TextComponent,
		button: ButtonComponent,
		image: ImageComponent,
	};

	const Component = allowedComponents[componentType];

	if (!Component) {
		console.warn(`Unknown component type: ${componentType}`);
		return null;
	}

	return <Component {...props} />;
};
```

### Angular Security

#### Built-in Sanitization

```typescript
import { Component, SecurityContext } from '@angular/core';
import { DomSanitizer, SafeHtml } from '@angular/platform-browser';

@Component({
	selector: 'app-safe-content',
	template: `
		<!-- Angular automatically sanitizes -->
		<div>{{ userContent }}</div>

		<!-- For HTML content, use sanitizer -->
		<div [innerHTML]="sanitizedHTML"></div>
	`,
})
export class SafeContentComponent {
	userContent: string = '';
	sanitizedHTML: SafeHtml = '';

	constructor(private sanitizer: DomSanitizer) {}

	setUserContent(content: string) {
		this.userContent = content;

		// Sanitize HTML content
		this.sanitizedHTML = this.sanitizer.sanitize(SecurityContext.HTML, content) || '';
	}
}
```

#### DomSanitizer Usage

```typescript
import { Injectable } from '@angular/core';
import { DomSanitizer, SafeHtml, SafeUrl, SafeResourceUrl } from '@angular/platform-browser';

@Injectable({
	providedIn: 'root',
})
export class SafeContentService {
	constructor(private sanitizer: DomSanitizer) {}

	sanitizeHtml(html: string): SafeHtml {
		return this.sanitizer.sanitize(SecurityContext.HTML, html) || '';
	}

	sanitizeUrl(url: string): SafeUrl {
		return this.sanitizer.sanitize(SecurityContext.URL, url) || '';
	}

	// ⚠️ Use with extreme caution
	bypassSecurityTrustHtml(html: string): SafeHtml {
		// Only use for content you absolutely trust
		return this.sanitizer.bypassSecurityTrustHtml(html);
	}

	// Safer approach: validate before bypassing
	safeBypassHtml(html: string): SafeHtml {
		// Implement strict validation
		if (this.isValidTrustedHTML(html)) {
			return this.sanitizer.bypassSecurityTrustHtml(html);
		}

		// Fallback to sanitized version
		return this.sanitizeHtml(html);
	}

	private isValidTrustedHTML(html: string): boolean {
		// Implement strict validation logic
		// Check for allowed tags, attributes, etc.
		const allowedTags = /<\/?(?:p|br|strong|em|ul|ol|li)\b[^>]*>/gi;
		const cleanedHTML = html.replace(allowedTags, '');

		// If anything remains after removing allowed tags, it's not safe
		return !/<[^>]+>/g.test(cleanedHTML);
	}
}
```

#### AOT Compilation Benefits

```typescript
// AOT compilation provides security benefits:
// 1. Template injection attacks are harder
// 2. Unused code is eliminated
// 3. Early detection of template errors

// Build with AOT (default in Angular CLI)
// ng build --aot

// Template security with AOT
@Component({
	template: `
		<!-- This would be caught at build time with AOT -->
		<div [innerHTML]="userTemplate"></div>
	`,
})
export class SecureComponent {
	// AOT prevents dynamic template compilation
	userTemplate = '<script>alert("XSS")</script>'; // Sanitized automatically
}
```

### Next.js Security

#### Secure Headers Configuration

```javascript
// next.config.js
const securityHeaders = [
	{
		key: 'X-DNS-Prefetch-Control',
		value: 'on',
	},
	{
		key: 'Strict-Transport-Security',
		value: 'max-age=63072000; includeSubDomains; preload',
	},
	{
		key: 'X-XSS-Protection',
		value: '1; mode=block',
	},
	{
		key: 'X-Frame-Options',
		value: 'DENY',
	},
	{
		key: 'X-Content-Type-Options',
		value: 'nosniff',
	},
	{
		key: 'Referrer-Policy',
		value: 'origin-when-cross-origin',
	},
	{
		key: 'Content-Security-Policy',
		value: [
			"default-src 'self'",
			"script-src 'self' 'unsafe-eval' 'unsafe-inline'",
			"style-src 'self' 'unsafe-inline'",
			"img-src 'self' blob: data:",
			"font-src 'self'",
			"object-src 'none'",
			"base-uri 'self'",
			"form-action 'self'",
			"frame-ancestors 'none'",
			'upgrade-insecure-requests',
		].join('; '),
	},
];

module.exports = {
	async headers() {
		return [
			{
				source: '/(.*)',
				headers: securityHeaders,
			},
		];
	},
};
```

#### Middleware for Authentication

```javascript
// middleware.js
import { NextResponse } from 'next/server';
import { jwtVerify } from 'jose';

const secret = new TextEncoder().encode(process.env.JWT_SECRET);

export async function middleware(request) {
	// Apply to protected routes
	if (request.nextUrl.pathname.startsWith('/dashboard')) {
		const token = request.cookies.get('auth-token')?.value;

		if (!token) {
			return NextResponse.redirect(new URL('/login', request.url));
		}

		try {
			await jwtVerify(token, secret);
			return NextResponse.next();
		} catch (error) {
			console.error('JWT verification failed:', error);
			return NextResponse.redirect(new URL('/login', request.url));
		}
	}

	return NextResponse.next();
}

export const config = {
	matcher: ['/dashboard/:path*'],
};
```

#### SSR/ISR Security Considerations

```javascript
// pages/profile.js
export async function getServerSideProps(context) {
	const { req } = context;

	// Validate authentication server-side
	const token = req.cookies['auth-token'];

	if (!token) {
		return {
			redirect: {
				destination: '/login',
				permanent: false,
			},
		};
	}

	try {
		const user = await validateToken(token);

		// Sanitize user data before sending to client
		const sanitizedUser = {
			id: user.id,
			name: user.name,
			email: user.email,
			// Don't send sensitive data to client
		};

		return {
			props: {
				user: sanitizedUser,
			},
		};
	} catch (error) {
		return {
			redirect: {
				destination: '/login',
				permanent: false,
			},
		};
	}
}
```

#### Using Helmet with Next.js

```javascript
// pages/_document.js
import Document, { Html, Head, Main, NextScript } from 'next/document';

class MyDocument extends Document {
	render() {
		return (
			<Html>
				<Head>
					{/* Security headers via meta tags */}
					<meta
						httpEquiv='X-Content-Type-Options'
						content='nosniff'
					/>
					<meta
						httpEquiv='X-Frame-Options'
						content='DENY'
					/>
					<meta
						httpEquiv='X-XSS-Protection'
						content='1; mode=block'
					/>

					{/* CSP meta tag */}
					<meta
						httpEquiv='Content-Security-Policy'
						content="default-src 'self'; script-src 'self' 'unsafe-inline'"
					/>
				</Head>
				<body>
					<Main />
					<NextScript />
				</body>
			</Html>
		);
	}
}

export default MyDocument;
```

---

## Security Tools & Monitoring

### Static Analysis Tools

#### ESLint Security Plugins

```bash
# Install security-focused ESLint plugins
npm install --save-dev eslint-plugin-security eslint-plugin-no-unsanitized
```

```javascript
// .eslintrc.js
module.exports = {
	plugins: ['security', 'no-unsanitized'],
	extends: ['plugin:security/recommended'],
	rules: {
		'security/detect-object-injection': 'error',
		'security/detect-non-literal-regexp': 'error',
		'security/detect-unsafe-regex': 'error',
		'security/detect-buffer-noassert': 'error',
		'security/detect-child-process': 'error',
		'security/detect-disable-mustache-escape': 'error',
		'security/detect-eval-with-expression': 'error',
		'security/detect-no-csrf-before-method-override': 'error',
		'security/detect-non-literal-fs-filename': 'error',
		'security/detect-non-literal-require': 'error',
		'security/detect-possible-timing-attacks': 'error',
		'security/detect-pseudoRandomBytes': 'error',
		'no-unsanitized/method': 'error',
		'no-unsanitized/property': 'error',
	},
};
```

#### SonarQube Integration

```yaml
# sonar-project.properties
sonar.projectKey=my-frontend-app
sonar.projectName=My Frontend App
sonar.projectVersion=1.0
sonar.sources=src
sonar.exclusions=node_modules/**,build/**,dist/**
sonar.javascript.lcov.reportPaths=coverage/lcov.info

# Security-focused quality gates
sonar.qualitygate.wait=true
```

### Dependency Scanning

#### Automated Dependency Auditing

```javascript
// scripts/security-audit.js
const { execSync } = require('child_process');
const fs = require('fs');

class SecurityAuditor {
	static async runAudit() {
		console.log('Running security audit...');

		try {
			// Run npm audit
			const auditResult = execSync('npm audit --json', { encoding: 'utf8' });
			const audit = JSON.parse(auditResult);

			// Check for high/critical vulnerabilities
			const criticalVulns = audit.metadata.vulnerabilities.critical || 0;
			const highVulns = audit.metadata.vulnerabilities.high || 0;

			if (criticalVulns > 0 || highVulns > 0) {
				console.error(`Found ${criticalVulns} critical and ${highVulns} high vulnerabilities`);
				process.exit(1);
			}

			console.log('No critical or high vulnerabilities found');
		} catch (error) {
			console.error('Audit failed:', error.message);
			process.exit(1);
		}
	}

	static async checkLicenses() {
		// Check for problematic licenses
		const licenseChecker = require('license-checker');

		licenseChecker.init(
			{
				start: './package.json',
				excludePrivatePackages: true,
			},
			(err, packages) => {
				if (err) {
					console.error('License check failed:', err);
					return;
				}

				const problematicLicenses = ['GPL-3.0', 'AGPL-3.0'];
				const issues = [];

				Object.entries(packages).forEach(([pkg, info]) => {
					if (problematicLicenses.includes(info.licenses)) {
						issues.push(`${pkg}: ${info.licenses}`);
					}
				});

				if (issues.length > 0) {
					console.warn('Potentially problematic licenses found:');
					issues.forEach((issue) => console.warn(`  ${issue}`));
				}
			}
		);
	}
}

// Run audit
SecurityAuditor.runAudit();
SecurityAuditor.checkLicenses();
```

#### GitHub Actions Security Workflow

```yaml
# .github/workflows/security.yml
name: Security Audit

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 2 * * 1' # Weekly on Monday at 2 AM

jobs:
  security-audit:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Use Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run npm audit
        run: npm audit --audit-level high

      - name: Run Snyk security scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high

      - name: Run ESLint security check
        run: npm run lint:security

      - name: Check for secrets
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          base: main
          head: HEAD
```

### Runtime Monitoring

#### Sentry Security Monitoring

```javascript
import * as Sentry from '@sentry/browser';

// Configure Sentry with security focus
Sentry.init({
	dsn: process.env.REACT_APP_SENTRY_DSN,
	environment: process.env.NODE_ENV,

	beforeSend(event) {
		// Filter sensitive data
		if (event.request) {
			delete event.request.cookies;
			delete event.request.headers?.Authorization;
		}

		// Log security-related errors
		if (event.exception) {
			const error = event.exception.values?.[0];
			if (error?.type?.includes('Security') || error?.value?.includes('XSS') || error?.value?.includes('CSRF')) {
				// Mark as security incident
				event.tags = { ...event.tags, security: true };
			}
		}

		return event;
	},
});

// Custom security event tracking
class SecurityMonitor {
	static trackSecurityEvent(eventType, details) {
		Sentry.addBreadcrumb({
			category: 'security',
			message: eventType,
			level: 'warning',
			data: details,
		});

		// Send to security team if critical
		if (details.severity === 'critical') {
			Sentry.captureMessage(`Security Event: ${eventType}`, 'error');
		}
	}

	static trackFailedLogin(attempts, ip) {
		this.trackSecurityEvent('failed_login', {
			attempts,
			ip,
			severity: attempts > 5 ? 'critical' : 'warning',
		});
	}

	static trackSuspiciousActivity(activity, context) {
		this.trackSecurityEvent('suspicious_activity', {
			activity,
			context,
			severity: 'warning',
		});
	}
}
```

#### Custom Security Monitoring

```javascript
// Security monitoring service
class SecurityMonitoringService {
	constructor() {
		this.events = [];
		this.thresholds = {
			failedLogins: 5,
			suspiciousRequests: 10,
			timeWindow: 300000, // 5 minutes
		};
	}

	logSecurityEvent(event) {
		const timestamp = Date.now();
		const securityEvent = {
			...event,
			timestamp,
			userAgent: navigator.userAgent,
			url: window.location.href,
		};

		this.events.push(securityEvent);
		this.checkThresholds();

		// Send to monitoring service
		this.sendToMonitoring(securityEvent);
	}

	checkThresholds() {
		const now = Date.now();
		const recentEvents = this.events.filter((event) => now - event.timestamp < this.thresholds.timeWindow);

		// Check for failed login attempts
		const failedLogins = recentEvents.filter((event) => event.type === 'failed_login').length;

		if (failedLogins >= this.thresholds.failedLogins) {
			this.triggerAlert('Multiple failed login attempts detected');
		}

		// Clean old events
		this.events = recentEvents;
	}

	triggerAlert(message) {
		console.error('SECURITY ALERT:', message);

		// Send to security team
		fetch('/api/security/alert', {
			method: 'POST',
			headers: { 'Content-Type': 'application/json' },
			body: JSON.stringify({
				message,
				timestamp: Date.now(),
				events: this.events.slice(-10), // Last 10 events
			}),
		});
	}

	sendToMonitoring(event) {
		// Send to your monitoring service
		fetch('/api/security/log', {
			method: 'POST',
			headers: { 'Content-Type': 'application/json' },
			body: JSON.stringify(event),
		}).catch((error) => {
			console.error('Failed to send security event:', error);
		});
	}
}

// Global security monitor
const securityMonitor = new SecurityMonitoringService();

// Monitor for suspicious activities
document.addEventListener('click', (event) => {
	// Detect potential clickjacking
	if (window.top !== window.self) {
		securityMonitor.logSecurityEvent({
			type: 'potential_clickjacking',
			target: event.target.tagName,
			severity: 'high',
		});
	}
});

// Monitor for XSS attempts
const originalInnerHTML = Element.prototype.innerHTML;
Element.prototype.innerHTML = function (value) {
	if (typeof value === 'string' && /<script/i.test(value)) {
		securityMonitor.logSecurityEvent({
			type: 'potential_xss',
			content: value.substring(0, 100),
			severity: 'critical',
		});
	}

	return originalInnerHTML.call(this, value);
};
```

### Vulnerability Databases

#### Integration with Security APIs

```javascript
// Vulnerability checker service
class VulnerabilityChecker {
	constructor(apiKey) {
		this.apiKey = apiKey;
		this.baseURL = 'https://api.security-database.com';
	}

	async checkPackage(packageName, version) {
		try {
			const response = await fetch(`${this.baseURL}/vulnerabilities/${packageName}/${version}`, {
				headers: {
					Authorization: `Bearer ${this.apiKey}`,
					'Content-Type': 'application/json',
				},
			});

			if (response.ok) {
				return await response.json();
			}

			throw new Error(`API request failed: ${response.status}`);
		} catch (error) {
			console.error('Vulnerability check failed:', error);
			return null;
		}
	}

	async checkAllDependencies() {
		const packageJson = require('./package.json');
		const dependencies = {
			...packageJson.dependencies,
			...packageJson.devDependencies,
		};

		const vulnerabilities = [];

		for (const [name, version] of Object.entries(dependencies)) {
			const cleanVersion = version.replace(/[\^~]/, '');
			const vulns = await this.checkPackage(name, cleanVersion);

			if (vulns && vulns.length > 0) {
				vulnerabilities.push({ package: name, version, vulnerabilities: vulns });
			}
		}

		return vulnerabilities;
	}
}

// Usage
const checker = new VulnerabilityChecker(process.env.SECURITY_API_KEY);
checker.checkAllDependencies().then((vulns) => {
	if (vulns.length > 0) {
		console.error('Vulnerabilities found:', vulns);
		process.exit(1);
	}
});
```

---

## Best Practices Checklist

### ✅ Authentication & Authorization

- [ ] Use HTTPS everywhere (no mixed content)
- [ ] Store tokens securely (prefer HttpOnly cookies over localStorage)
- [ ] Implement proper session management with timeout
- [ ] Use strong password policies and validation
- [ ] Implement multi-factor authentication (MFA) where appropriate
- [ ] Use secure password hashing (bcrypt, Argon2)
- [ ] Implement account lockout after failed attempts
- [ ] Validate user permissions on every request
- [ ] Use principle of least privilege for user roles
- [ ] Implement secure logout (clear all tokens/sessions)

### ✅ Input Validation & Output Encoding

- [ ] Validate all user inputs on both client and server
- [ ] Sanitize HTML content before rendering
- [ ] Use parameterized queries to prevent SQL injection
- [ ] Escape output based on context (HTML, JavaScript, CSS, URL)
- [ ] Implement Content Security Policy (CSP)
- [ ] Validate file uploads (type, size, content)
- [ ] Use allowlists instead of blocklists for validation
- [ ] Implement rate limiting for API endpoints
- [ ] Validate and sanitize URL parameters
- [ ] Use proper encoding for different contexts

### ✅ Cross-Site Scripting (XSS) Prevention

- [ ] Escape all user-generated content
- [ ] Use Content Security Policy with strict directives
- [ ] Avoid using innerHTML with user content
- [ ] Use textContent instead of innerHTML when possible
- [ ] Sanitize HTML with trusted libraries (DOMPurify)
- [ ] Validate and encode data in URL parameters
- [ ] Use secure templating engines
- [ ] Implement proper error handling (don't expose sensitive info)
- [ ] Use nonces or hashes for inline scripts/styles
- [ ] Regular security testing for XSS vulnerabilities

### ✅ Cross-Site Request Forgery (CSRF) Prevention

- [ ] Implement CSRF tokens for state-changing operations
- [ ] Use SameSite cookie attribute (Strict or Lax)
- [ ] Validate referrer headers for sensitive operations
- [ ] Use double-submit cookie pattern where appropriate
- [ ] Implement proper CORS configuration
- [ ] Avoid using GET requests for state changes
- [ ] Use custom headers for AJAX requests
- [ ] Implement request origin validation
- [ ] Use framework-provided CSRF protection
- [ ] Test CSRF protection regularly

### ✅ Secure Communication

- [ ] Use HTTPS for all communications
- [ ] Implement HTTP Strict Transport Security (HSTS)
- [ ] Use secure cookie flags (Secure, HttpOnly, SameSite)
- [ ] Implement proper certificate validation
- [ ] Use strong TLS configuration (TLS 1.2+)
- [ ] Implement certificate pinning where appropriate
- [ ] Validate SSL/TLS certificates
- [ ] Use secure protocols for WebSocket connections
- [ ] Implement proper API authentication
- [ ] Monitor for mixed content issues

### ✅ Dependency Management

- [ ] Keep all dependencies updated
- [ ] Regularly run security audits (npm audit, Snyk)
- [ ] Use lock files (package-lock.json, yarn.lock)
- [ ] Implement automated dependency scanning
- [ ] Review third-party packages before installation
- [ ] Use private registries for internal packages
- [ ] Implement Subresource Integrity (SRI) for CDN resources
- [ ] Monitor for vulnerable dependencies
- [ ] Use tools like Dependabot for automated updates
- [ ] Regularly review and remove unused dependencies

### ✅ Security Headers

- [ ] Implement Content Security Policy (CSP)
- [ ] Use X-Frame-Options or frame-ancestors
- [ ] Set X-Content-Type-Options: nosniff
- [ ] Use X-XSS-Protection header
- [ ] Implement Referrer-Policy
- [ ] Use Feature-Policy/Permissions-Policy
- [ ] Set appropriate Cache-Control headers
- [ ] Use Strict-Transport-Security (HSTS)
- [ ] Implement proper CORS headers
- [ ] Use security-focused meta tags

### ✅ Error Handling & Logging

- [ ] Implement proper error handling (don't expose stack traces)
- [ ] Log security events and failed authentication attempts
- [ ] Use structured logging for security events
- [ ] Implement log monitoring and alerting
- [ ] Don't log sensitive information (passwords, tokens)
- [ ] Implement proper error pages (don't reveal system info)
- [ ] Use centralized logging for security analysis
- [ ] Implement log retention policies
- [ ] Monitor for suspicious patterns in logs
- [ ] Use security information and event management (SIEM)

### ✅ Client-Side Security

- [ ] Minimize sensitive data stored on client
- [ ] Use secure storage mechanisms appropriately
- [ ] Implement proper session timeout
- [ ] Use secure random number generation
- [ ] Implement clickjacking protection
- [ ] Validate data before processing
- [ ] Use secure coding practices
- [ ] Implement proper logout functionality
- [ ] Use secure communication protocols
- [ ] Regular security code reviews

### ✅ Monitoring & Testing

- [ ] Implement security monitoring and alerting
- [ ] Use automated security testing tools
- [ ] Conduct regular penetration testing
- [ ] Implement vulnerability scanning
- [ ] Use static code analysis tools
- [ ] Monitor for security incidents
- [ ] Implement incident response procedures
- [ ] Use security-focused linting rules
- [ ] Regular security training for developers
- [ ] Implement security metrics and KPIs

---

## Conclusion

Frontend security is a critical aspect of web development that requires continuous attention and a proactive approach. The landscape of security threats is constantly evolving, making it essential to stay informed about new vulnerabilities and defense mechanisms.

### Key Takeaways

1. **Security is Everyone's Responsibility**: Every developer, designer, and stakeholder must understand and prioritize security
2. **Defense in Depth**: Implement multiple layers of security controls rather than relying on a single solution
3. **Secure by Design**: Consider security implications from the initial design phase, not as an afterthought
4. **Continuous Monitoring**: Security is not a one-time implementation but requires ongoing monitoring and updates
5. **Stay Informed**: Keep up with the latest security threats, vulnerabilities, and best practices

### Security-First Mindset

Adopting a security-first mindset means:

#### During Development

- **Threat Modeling**: Consider potential attack vectors during design
- **Secure Coding**: Follow secure coding practices and guidelines
- **Code Reviews**: Include security considerations in all code reviews
- **Testing**: Implement security testing as part of the development process

#### During Deployment

- **Secure Configuration**: Ensure production environments are securely configured
- **Monitoring**: Implement comprehensive security monitoring
- **Incident Response**: Have procedures in place for security incidents
- **Regular Updates**: Keep all systems and dependencies updated

#### Ongoing Maintenance

- **Vulnerability Management**: Regularly scan for and address vulnerabilities
- **Security Training**: Provide ongoing security education for the team
- **Compliance**: Ensure adherence to relevant security standards and regulations
- **Continuous Improvement**: Regularly review and improve security measures

### Security as a Continuous Process

Security is not a destination but a journey that requires:

1. **Regular Assessment**: Continuously evaluate your security posture
2. **Adaptation**: Adjust security measures as threats evolve
3. **Learning**: Stay updated with new security research and techniques
4. **Collaboration**: Work with security experts and the broader community
5. **Investment**: Allocate appropriate resources to security initiatives

### The Cost of Insecurity

Remember that the cost of implementing security measures is typically far less than the cost of a security breach:

- **Financial Impact**: Direct costs of incident response, legal fees, and regulatory fines
- **Reputation Damage**: Loss of customer trust and brand reputation
- **Operational Disruption**: Downtime and recovery efforts
- **Competitive Disadvantage**: Loss of market position due to security concerns

### Resources for Continued Learning

#### Essential Resources

- **OWASP (Open Web Application Security Project)**: [owasp.org](https://owasp.org)
- **Mozilla Developer Network Security**: [developer.mozilla.org/en-US/docs/Web/Security](https://developer.mozilla.org/en-US/docs/Web/Security)
- **Google Web Fundamentals Security**: [web.dev/secure](https://web.dev/secure)

#### Framework Documentation

- **React Security**: [react.dev/learn/security](https://react.dev/learn/security)
- **Angular Security**: [angular.io/guide/security](https://angular.io/guide/security)
- **Next.js Security**: [nextjs.org/docs/advanced-features/security-headers](https://nextjs.org/docs/advanced-features/security-headers)

#### Security Communities

- **OWASP Local Chapters**: Local meetups and events
- **Security Conferences**: BSides, OWASP AppSec, DEF CON
- **Online Communities**: Reddit r/netsec, Stack Overflow Security
- **Security Blogs**: Krebs on Security, Schneier on Security, SANS Internet Storm Center

### Final Thoughts

Building secure frontend applications requires a combination of technical knowledge, practical skills, and the right mindset. By following the practices outlined in this guide, staying informed about emerging threats, and maintaining a security-first approach to development, you can significantly reduce the risk of security vulnerabilities in your applications.

Remember that security is not about achieving perfection but about implementing reasonable and proportionate measures to protect your users and your organization. Start with the fundamentals, build upon them gradually, and always be prepared to adapt as the security landscape evolves.

The investment in security today will pay dividends in the form of user trust, regulatory compliance, and business continuity tomorrow. Make security a core part of your development culture, and your applications will be better positioned to withstand the challenges of an increasingly complex threat landscape.
