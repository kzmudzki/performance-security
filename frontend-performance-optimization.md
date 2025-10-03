# Frontend Performance Optimization: A Comprehensive Guide

## Table of Contents

1. [Introduction](#introduction)
2. [General Performance Techniques](#general-performance-techniques)
3. [React-Specific Optimizations](#react-specific-optimizations)
4. [Angular-Specific Optimizations](#angular-specific-optimizations)
5. [Next.js-Specific Optimizations](#nextjs-specific-optimizations)
6. [Testing & Monitoring Performance](#testing--monitoring-performance)
7. [Best Practices Checklist](#best-practices-checklist)
8. [Tools & Resources](#tools--resources)
9. [Conclusion](#conclusion)

---

## Introduction

### Why Frontend Performance Matters

Frontend performance is not just a technical concern—it's a business imperative that directly impacts:

- **User Experience (UX)**: Fast-loading applications create positive user experiences and reduce bounce rates
- **Search Engine Optimization (SEO)**: Google's Core Web Vitals are ranking factors that affect search visibility
- **Conversion Rates**: Studies show that a 100ms delay can reduce conversion rates by 7%
- **Accessibility**: Performance improvements benefit users with slower devices and limited connectivity
- **Business Revenue**: Amazon found that every 100ms of latency cost them 1% in sales

### Key Performance Metrics

Understanding performance metrics is crucial for optimization:

#### Core Web Vitals

- **Largest Contentful Paint (LCP)**: Measures loading performance (should be < 2.5s)
- **First Input Delay (FID)**: Measures interactivity (should be < 100ms)
- **Cumulative Layout Shift (CLS)**: Measures visual stability (should be < 0.1)

#### Additional Important Metrics

- **Time to First Byte (TTFB)**: Server response time (should be < 600ms)
- **Time to Interactive (TTI)**: When the page becomes fully interactive
- **Total Blocking Time (TBT)**: Time between FCP and TTI when main thread is blocked

### How to Measure Performance

#### Lighthouse

Google's automated tool for auditing web pages:

```bash
# Install Lighthouse CLI
npm install -g lighthouse

# Run audit
lighthouse https://example.com --output html --output-path ./report.html
```

#### Web Vitals Library

```javascript
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

getCLS(console.log);
getFID(console.log);
getFCP(console.log);
getLCP(console.log);
getTTFB(console.log);
```

#### Chrome DevTools

- Performance tab for detailed profiling
- Network tab for resource analysis
- Coverage tab for unused code detection

---

## General Performance Techniques

### Code Splitting & Lazy Loading

Code splitting reduces initial bundle size by loading code on-demand.

#### Dynamic Imports

```javascript
// Instead of static import
import { heavyLibrary } from './heavy-library';

// Use dynamic import
const loadHeavyFeature = async () => {
	const { heavyLibrary } = await import('./heavy-library');
	return heavyLibrary;
};

// Route-based code splitting
const LazyComponent = React.lazy(() => import('./LazyComponent'));
```

#### Webpack Bundle Splitting

```javascript
// webpack.config.js
module.exports = {
	optimization: {
		splitChunks: {
			chunks: 'all',
			cacheGroups: {
				vendor: {
					test: /[\\/]node_modules[\\/]/,
					name: 'vendors',
					chunks: 'all',
				},
				common: {
					name: 'common',
					minChunks: 2,
					chunks: 'all',
				},
			},
		},
	},
};
```

### Tree Shaking & Dead Code Elimination

Remove unused code from your bundles.

#### ES6 Modules for Tree Shaking

```javascript
// ❌ Bad - imports entire library
import _ from 'lodash';

// ✅ Good - imports only needed functions
import { debounce, throttle } from 'lodash';

// ✅ Even better - use specific imports
import debounce from 'lodash/debounce';
```

#### Webpack Tree Shaking Configuration

```javascript
// webpack.config.js
module.exports = {
	mode: 'production',
	optimization: {
		usedExports: true,
		sideEffects: false, // or array of files with side effects
	},
};
```

### Caching & Service Workers

Implement effective caching strategies for better performance.

#### Service Worker for Caching

```javascript
// service-worker.js
const CACHE_NAME = 'app-cache-v1';
const urlsToCache = ['/', '/static/css/main.css', '/static/js/main.js'];

self.addEventListener('install', (event) => {
	event.waitUntil(caches.open(CACHE_NAME).then((cache) => cache.addAll(urlsToCache)));
});

self.addEventListener('fetch', (event) => {
	event.respondWith(
		caches.match(event.request).then((response) => {
			// Return cached version or fetch from network
			return response || fetch(event.request);
		})
	);
});
```

#### HTTP Caching Headers

```javascript
// Express.js example
app.use(
	express.static('public', {
		maxAge: '1y', // Cache static assets for 1 year
		etag: true,
		lastModified: true,
	})
);

// Cache-Control for different resource types
app.get('/api/*', (req, res, next) => {
	res.set('Cache-Control', 'no-cache');
	next();
});
```

### Image Optimization

Images often represent the largest portion of page weight.

#### Next-Gen Image Formats

```html
<!-- Use picture element for format fallbacks -->
<picture>
	<source
		srcset="image.avif"
		type="image/avif" />
	<source
		srcset="image.webp"
		type="image/webp" />
	<img
		src="image.jpg"
		alt="Description"
		loading="lazy" />
</picture>
```

#### Responsive Images

```html
<!-- Responsive images with srcset -->
<img
	src="image-400.jpg"
	srcset="image-400.jpg 400w, image-800.jpg 800w, image-1200.jpg 1200w"
	sizes="(max-width: 400px) 400px, (max-width: 800px) 800px, 1200px"
	alt="Description"
	loading="lazy" />
```

#### Image Lazy Loading

```javascript
// Intersection Observer for lazy loading
const imageObserver = new IntersectionObserver((entries, observer) => {
	entries.forEach((entry) => {
		if (entry.isIntersecting) {
			const img = entry.target;
			img.src = img.dataset.src;
			img.classList.remove('lazy');
			observer.unobserve(img);
		}
	});
});

document.querySelectorAll('img[data-src]').forEach((img) => {
	imageObserver.observe(img);
});
```

### Minification & Compression

Reduce file sizes through minification and compression.

#### Webpack Minification

```javascript
// webpack.config.js
const TerserPlugin = require('terser-webpack-plugin');

module.exports = {
	optimization: {
		minimize: true,
		minimizer: [
			new TerserPlugin({
				terserOptions: {
					compress: {
						drop_console: true, // Remove console.log in production
					},
				},
			}),
		],
	},
};
```

#### Gzip/Brotli Compression

```javascript
// Express.js with compression
const compression = require('compression');
app.use(compression());

// Nginx configuration
// gzip on;
// gzip_types text/plain text/css application/json application/javascript;
// brotli on;
// brotli_types text/plain text/css application/json application/javascript;
```

### Network Optimizations

Optimize network requests and resource delivery.

#### Resource Hints

```html
<!-- DNS prefetch for external domains -->
<link
	rel="dns-prefetch"
	href="//fonts.googleapis.com" />

<!-- Preconnect for critical third-party origins -->
<link
	rel="preconnect"
	href="https://fonts.gstatic.com"
	crossorigin />

<!-- Prefetch resources likely to be needed -->
<link
	rel="prefetch"
	href="/next-page.html" />

<!-- Preload critical resources -->
<link
	rel="preload"
	href="/critical.css"
	as="style" />
<link
	rel="preload"
	href="/hero-image.jpg"
	as="image" />
```

#### HTTP/2 Server Push

```javascript
// Express.js with HTTP/2 push
app.get('/', (req, res) => {
	// Push critical resources
	res.push('/critical.css', { as: 'style' });
	res.push('/app.js', { as: 'script' });
	res.render('index');
});
```

---

## React-Specific Optimizations

### React Rendering Lifecycle and Reconciliation

Understanding React's rendering process is key to optimization.

#### React Rendering Process

1. **Trigger**: State change or parent re-render
2. **Render**: Create new virtual DOM tree
3. **Reconciliation**: Compare with previous tree
4. **Commit**: Update actual DOM

### Memoization Techniques

Prevent unnecessary re-renders with memoization.

#### React.memo

```javascript
// Memoize functional components
const ExpensiveComponent = React.memo(({ data, onUpdate }) => {
	return (
		<div>
			{data.map((item) => (
				<Item
					key={item.id}
					item={item}
				/>
			))}
		</div>
	);
});

// Custom comparison function
const MyComponent = React.memo(
	({ user, posts }) => {
		// Component implementation
	},
	(prevProps, nextProps) => {
		// Return true if props are equal (skip re-render)
		return prevProps.user.id === nextProps.user.id && prevProps.posts.length === nextProps.posts.length;
	}
);
```

#### useMemo and useCallback

```javascript
import { useMemo, useCallback, useState } from 'react';

const ExpensiveList = ({ items, filter }) => {
	// Memoize expensive calculations
	const filteredItems = useMemo(() => {
		return items.filter((item) => item.category === filter);
	}, [items, filter]);

	// Memoize event handlers
	const handleItemClick = useCallback((itemId) => {
		// Handle click logic
		console.log('Clicked item:', itemId);
	}, []); // Empty dependency array if no dependencies

	return (
		<div>
			{filteredItems.map((item) => (
				<Item
					key={item.id}
					item={item}
					onClick={handleItemClick}
				/>
			))}
		</div>
	);
};
```

### Virtualization

Handle large lists efficiently with virtualization.

#### React Window

```javascript
import { FixedSizeList as List } from 'react-window';

const Row = ({ index, style, data }) => <div style={style}>Item {data[index].name}</div>;

const VirtualizedList = ({ items }) => (
	<List
		height={600}
		itemCount={items.length}
		itemSize={50}
		itemData={items}>
		{Row}
	</List>
);
```

#### React Virtualized (Alternative)

```javascript
import { List, AutoSizer } from 'react-virtualized';

const VirtualList = ({ items }) => {
	const rowRenderer = ({ key, index, style }) => (
		<div
			key={key}
			style={style}>
			{items[index].name}
		</div>
	);

	return (
		<AutoSizer>
			{({ height, width }) => (
				<List
					height={height}
					width={width}
					rowCount={items.length}
					rowHeight={50}
					rowRenderer={rowRenderer}
				/>
			)}
		</AutoSizer>
	);
};
```

### State Management Optimization

Avoid prop drilling and optimize state updates.

#### Context Optimization

```javascript
// Split contexts to avoid unnecessary re-renders
const UserContext = createContext();
const ThemeContext = createContext();

// Use multiple providers instead of one large context
const App = () => (
	<UserProvider>
		<ThemeProvider>
			<AppContent />
		</ThemeProvider>
	</UserProvider>
);

// Memoize context values
const UserProvider = ({ children }) => {
	const [user, setUser] = useState(null);

	const value = useMemo(
		() => ({
			user,
			setUser,
		}),
		[user]
	);

	return <UserContext.Provider value={value}>{children}</UserContext.Provider>;
};
```

#### Zustand for Efficient State Management

```javascript
import { create } from 'zustand';

const useStore = create((set, get) => ({
	items: [],
	filter: 'all',

	// Optimized selectors
	filteredItems: () => {
		const { items, filter } = get();
		return items.filter((item) => filter === 'all' || item.status === filter);
	},

	addItem: (item) =>
		set((state) => ({
			items: [...state.items, item],
		})),

	setFilter: (filter) => set({ filter }),
}));

// Use selectors to prevent unnecessary re-renders
const ItemList = () => {
	const filteredItems = useStore((state) => state.filteredItems());
	return (
		<div>
			{filteredItems.map((item) => (
				<Item
					key={item.id}
					item={item}
				/>
			))}
		</div>
	);
};
```

### Suspense & Concurrent Rendering

Leverage React's concurrent features for better UX.

#### Suspense for Code Splitting

```javascript
import { Suspense, lazy } from 'react';

const LazyComponent = lazy(() => import('./LazyComponent'));

const App = () => (
	<Suspense fallback={<div>Loading...</div>}>
		<LazyComponent />
	</Suspense>
);
```

#### useTransition for Non-Blocking Updates

```javascript
import { useTransition, useState } from 'react';

const SearchResults = () => {
	const [query, setQuery] = useState('');
	const [results, setResults] = useState([]);
	const [isPending, startTransition] = useTransition();

	const handleSearch = (newQuery) => {
		setQuery(newQuery); // Urgent update

		startTransition(() => {
			// Non-urgent update that can be interrupted
			setResults(searchData(newQuery));
		});
	};

	return (
		<div>
			<input
				value={query}
				onChange={(e) => handleSearch(e.target.value)}
			/>
			{isPending && <div>Searching...</div>}
			<ResultsList results={results} />
		</div>
	);
};
```

### Production Builds & Profiling

Optimize React applications for production.

#### React DevTools Profiler

```javascript
import { Profiler } from 'react';

const onRenderCallback = (id, phase, actualDuration) => {
	console.log('Component:', id);
	console.log('Phase:', phase);
	console.log('Duration:', actualDuration);
};

const App = () => (
	<Profiler
		id='App'
		onRender={onRenderCallback}>
		<MainContent />
	</Profiler>
);
```

#### Build Optimization

```javascript
// package.json scripts
{
  "scripts": {
    "build": "react-scripts build",
    "analyze": "npm run build && npx serve -s build",
    "bundle-analyzer": "npm run build && npx webpack-bundle-analyzer build/static/js/*.js"
  }
}
```

---

## Angular-Specific Optimizations

### Change Detection Strategies

Optimize Angular's change detection for better performance.

#### OnPush Change Detection

```typescript
import { Component, ChangeDetectionStrategy, Input } from '@angular/core';

@Component({
	selector: 'app-optimized',
	template: `
		<div>{{ data.name }}</div>
		<button (click)="updateData()">Update</button>
	`,
	changeDetection: ChangeDetectionStrategy.OnPush,
})
export class OptimizedComponent {
	@Input() data: any;

	constructor(private cdr: ChangeDetectorRef) {}

	updateData() {
		// Manually trigger change detection when needed
		this.cdr.markForCheck();
	}
}
```

#### TrackBy Functions

```typescript
@Component({
	template: `
		<div *ngFor="let item of items; trackBy: trackByFn">
			{{ item.name }}
		</div>
	`,
})
export class ListComponent {
	items: Item[] = [];

	trackByFn(index: number, item: Item): any {
		return item.id; // Use unique identifier
	}
}
```

### Ahead-of-Time (AOT) Compilation

AOT compilation provides better performance and smaller bundles.

```bash
# Build with AOT (default in Angular CLI)
ng build --prod

# AOT benefits:
# - Smaller bundle sizes
# - Faster rendering
# - Early detection of template errors
# - Better tree-shaking
```

### Angular CLI Build Optimizations

Configure Angular CLI for optimal builds.

#### angular.json Configuration

```json
{
	"projects": {
		"app": {
			"architect": {
				"build": {
					"configurations": {
						"production": {
							"optimization": true,
							"outputHashing": "all",
							"sourceMap": false,
							"extractCss": true,
							"namedChunks": false,
							"extractLicenses": true,
							"vendorChunk": false,
							"buildOptimizer": true,
							"budgets": [
								{
									"type": "initial",
									"maximumWarning": "2mb",
									"maximumError": "5mb"
								}
							]
						}
					}
				}
			}
		}
	}
}
```

### Lazy Loading Modules & Components

Implement lazy loading for better initial load times.

#### Lazy Loading Routes

```typescript
// app-routing.module.ts
const routes: Routes = [
	{
		path: 'feature',
		loadChildren: () => import('./feature/feature.module').then((m) => m.FeatureModule),
	},
	{
		path: 'admin',
		loadChildren: () => import('./admin/admin.module').then((m) => m.AdminModule),
	},
];
```

#### Lazy Loading Components

```typescript
import { Component, ViewContainerRef, ComponentFactoryResolver } from '@angular/core';

@Component({
	template: `
		<button (click)="loadComponent()">Load Component</button>
		<ng-container #container></ng-container>
	`,
})
export class LazyLoaderComponent {
	constructor(private viewContainer: ViewContainerRef, private resolver: ComponentFactoryResolver) {}

	async loadComponent() {
		const { LazyComponent } = await import('./lazy.component');
		const factory = this.resolver.resolveComponentFactory(LazyComponent);
		this.viewContainer.createComponent(factory);
	}
}
```

### Using ngZone.runOutsideAngular

Optimize performance by running code outside Angular's zone.

```typescript
import { Component, NgZone } from '@angular/core';

@Component({
	template: `<canvas #canvas></canvas>`,
})
export class AnimationComponent {
	constructor(private ngZone: NgZone) {}

	startAnimation() {
		// Run animation outside Angular's change detection
		this.ngZone.runOutsideAngular(() => {
			const animate = () => {
				// Animation logic that doesn't need change detection
				this.updateCanvas();
				requestAnimationFrame(animate);
			};
			animate();
		});
	}

	updateCanvas() {
		// Canvas drawing logic
	}
}
```

### Angular Universal (SSR)

Implement server-side rendering for better performance and SEO.

```bash
# Add Angular Universal
ng add @nguniversal/express-engine

# Build and serve
npm run build:ssr
npm run serve:ssr
```

```typescript
// app.server.module.ts
import { NgModule } from '@angular/core';
import { ServerModule } from '@angular/platform-server';
import { AppModule } from './app.module';
import { AppComponent } from './app.component';

@NgModule({
	imports: [AppModule, ServerModule],
	bootstrap: [AppComponent],
})
export class AppServerModule {}
```

### Profiling with Angular DevTools

Use Angular DevTools for performance analysis.

```typescript
// Enable profiling in development
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

if (environment.production) {
	enableProdMode();
}

// Install Angular DevTools browser extension
// Use the Profiler tab to analyze component performance
```

---

## Next.js-Specific Optimizations

### Static Site Generation (SSG) vs Server-Side Rendering (SSR) vs ISR

Choose the right rendering strategy for your use case.

#### Static Site Generation (SSG)

```javascript
// pages/blog/[slug].js
export async function getStaticProps({ params }) {
	const post = await getPost(params.slug);

	return {
		props: { post },
		revalidate: 60, // ISR: revalidate every 60 seconds
	};
}

export async function getStaticPaths() {
	const posts = await getAllPosts();

	return {
		paths: posts.map((post) => ({ params: { slug: post.slug } })),
		fallback: 'blocking', // or true, or false
	};
}
```

#### Server-Side Rendering (SSR)

```javascript
// pages/profile.js
export async function getServerSideProps(context) {
	const { req } = context;
	const user = await getUserFromSession(req);

	return {
		props: { user },
	};
}
```

#### Incremental Static Regeneration (ISR)

```javascript
// pages/products/[id].js
export async function getStaticProps({ params }) {
	const product = await getProduct(params.id);

	return {
		props: { product },
		revalidate: 3600, // Revalidate every hour
	};
}
```

### Image Optimization with next/image

Leverage Next.js built-in image optimization.

```javascript
import Image from 'next/image';

const OptimizedImages = () => (
	<div>
		{/* Responsive image with automatic optimization */}
		<Image
			src='/hero.jpg'
			alt='Hero image'
			width={800}
			height={600}
			priority // Load immediately for above-the-fold content
			placeholder='blur'
			blurDataURL='data:image/jpeg;base64,...'
		/>

		{/* Fill container */}
		<div style={{ position: 'relative', width: '100%', height: '400px' }}>
			<Image
				src='/background.jpg'
				alt='Background'
				fill
				style={{ objectFit: 'cover' }}
			/>
		</div>

		{/* External images */}
		<Image
			src='https://example.com/image.jpg'
			alt='External image'
			width={400}
			height={300}
			unoptimized={false} // Enable optimization for external images
		/>
	</div>
);
```

#### Image Configuration

```javascript
// next.config.js
module.exports = {
	images: {
		domains: ['example.com', 'cdn.example.com'],
		formats: ['image/avif', 'image/webp'],
		deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
		imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
	},
};
```

### Script Loading Strategies

Optimize third-party script loading with next/script.

```javascript
import Script from 'next/script';

const ScriptOptimization = () => (
	<div>
		{/* Load after page is interactive */}
		<Script
			src='https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID'
			strategy='afterInteractive'
		/>

		{/* Load lazily when needed */}
		<Script
			src='https://connect.facebook.net/en_US/sdk.js'
			strategy='lazyOnload'
		/>

		{/* Inline script with optimization */}
		<Script
			id='google-analytics'
			strategy='afterInteractive'>
			{`
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', 'GA_MEASUREMENT_ID');
      `}
		</Script>
	</div>
);
```

### Middleware & Edge Functions Performance

Optimize middleware for better performance.

```javascript
// middleware.js
import { NextResponse } from 'next/server';

export function middleware(request) {
	// Lightweight operations only
	const country = request.geo?.country || 'US';

	// Avoid heavy computations in middleware
	if (request.nextUrl.pathname.startsWith('/api/')) {
		// Add headers for API routes
		const response = NextResponse.next();
		response.headers.set('x-country', country);
		return response;
	}

	return NextResponse.next();
}

export const config = {
	matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'],
};
```

### Bundle Analysis

Analyze and optimize your Next.js bundles.

```javascript
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
	enabled: process.env.ANALYZE === 'true',
});

module.exports = withBundleAnalyzer({
	// Next.js config
	experimental: {
		optimizeCss: true,
	},
	compiler: {
		removeConsole: process.env.NODE_ENV === 'production',
	},
});
```

```bash
# Analyze bundle
ANALYZE=true npm run build
```

### Performance Monitoring

Monitor Next.js application performance.

```javascript
// pages/_app.js
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

export function reportWebVitals(metric) {
	// Send to analytics service
	console.log(metric);

	// Example: Send to Google Analytics
	if (typeof window !== 'undefined' && window.gtag) {
		window.gtag('event', metric.name, {
			event_category: 'Web Vitals',
			value: Math.round(metric.value),
			event_label: metric.id,
			non_interaction: true,
		});
	}
}

function MyApp({ Component, pageProps }) {
	return <Component {...pageProps} />;
}

export default MyApp;
```

---

## Testing & Monitoring Performance

### Profiling in Chrome DevTools

Master Chrome DevTools for performance analysis.

#### Performance Tab Analysis

```javascript
// Mark performance events in your code
performance.mark('component-render-start');
// Component rendering logic
performance.mark('component-render-end');
performance.measure('component-render', 'component-render-start', 'component-render-end');

// Measure function execution time
const measureFunction = (fn, name) => {
	return (...args) => {
		performance.mark(`${name}-start`);
		const result = fn.apply(this, args);
		performance.mark(`${name}-end`);
		performance.measure(name, `${name}-start`, `${name}-end`);
		return result;
	};
};
```

#### Memory Profiling

```javascript
// Monitor memory usage
const measureMemory = () => {
	if ('memory' in performance) {
		console.log({
			usedJSHeapSize: performance.memory.usedJSHeapSize,
			totalJSHeapSize: performance.memory.totalJSHeapSize,
			jsHeapSizeLimit: performance.memory.jsHeapSizeLimit,
		});
	}
};

// Call periodically to monitor memory leaks
setInterval(measureMemory, 5000);
```

### Lighthouse CI

Automate performance testing with Lighthouse CI.

```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI
on: [push]
jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Use Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run build
      - name: Run Lighthouse CI
        run: |
          npm install -g @lhci/cli@0.12.x
          lhci autorun
```

```javascript
// lighthouserc.js
module.exports = {
	ci: {
		collect: {
			url: ['http://localhost:3000/', 'http://localhost:3000/about'],
			startServerCommand: 'npm start',
		},
		assert: {
			assertions: {
				'categories:performance': ['warn', { minScore: 0.9 }],
				'categories:accessibility': ['error', { minScore: 0.9 }],
			},
		},
		upload: {
			target: 'temporary-public-storage',
		},
	},
};
```

### Real User Monitoring (RUM)

Implement RUM for production performance insights.

#### Sentry Performance Monitoring

```javascript
import * as Sentry from '@sentry/browser';
import { Integrations } from '@sentry/tracing';

Sentry.init({
	dsn: 'YOUR_DSN',
	integrations: [new Integrations.BrowserTracing()],
	tracesSampleRate: 0.1, // Adjust based on traffic
});

// Custom performance tracking
const transaction = Sentry.startTransaction({
	name: 'User Checkout Flow',
});

// Track specific operations
const span = transaction.startChild({
	op: 'payment-processing',
	description: 'Process payment with Stripe',
});

// Complete tracking
span.finish();
transaction.finish();
```

#### Custom RUM Implementation

```javascript
class PerformanceMonitor {
	constructor(endpoint) {
		this.endpoint = endpoint;
		this.metrics = {};
		this.init();
	}

	init() {
		// Collect Core Web Vitals
		import('web-vitals').then(({ getCLS, getFID, getFCP, getLCP, getTTFB }) => {
			getCLS(this.sendMetric.bind(this));
			getFID(this.sendMetric.bind(this));
			getFCP(this.sendMetric.bind(this));
			getLCP(this.sendMetric.bind(this));
			getTTFB(this.sendMetric.bind(this));
		});

		// Monitor long tasks
		this.observeLongTasks();

		// Monitor resource loading
		this.observeResources();
	}

	sendMetric(metric) {
		fetch(this.endpoint, {
			method: 'POST',
			body: JSON.stringify({
				name: metric.name,
				value: metric.value,
				id: metric.id,
				url: window.location.href,
				userAgent: navigator.userAgent,
				timestamp: Date.now(),
			}),
			headers: {
				'Content-Type': 'application/json',
			},
		}).catch(console.error);
	}

	observeLongTasks() {
		if ('PerformanceObserver' in window) {
			const observer = new PerformanceObserver((list) => {
				list.getEntries().forEach((entry) => {
					if (entry.duration > 50) {
						this.sendMetric({
							name: 'long-task',
							value: entry.duration,
							id: `long-task-${Date.now()}`,
						});
					}
				});
			});
			observer.observe({ entryTypes: ['longtask'] });
		}
	}

	observeResources() {
		if ('PerformanceObserver' in window) {
			const observer = new PerformanceObserver((list) => {
				list.getEntries().forEach((entry) => {
					if (entry.transferSize > 100000) {
						// Resources > 100KB
						this.sendMetric({
							name: 'large-resource',
							value: entry.transferSize,
							id: entry.name,
						});
					}
				});
			});
			observer.observe({ entryTypes: ['resource'] });
		}
	}
}

// Initialize monitoring
const monitor = new PerformanceMonitor('/api/metrics');
```

### Synthetic Monitoring

Set up synthetic monitoring for continuous performance testing.

#### WebPageTest API

```javascript
// webpagetest-monitor.js
const WebPageTest = require('webpagetest');
const wpt = new WebPageTest('www.webpagetest.org', 'YOUR_API_KEY');

const runTest = async (url) => {
	return new Promise((resolve, reject) => {
		wpt.runTest(
			url,
			{
				location: 'Dulles:Chrome',
				runs: 3,
				firstViewOnly: false,
				pollResults: 5,
				video: true,
			},
			(err, data) => {
				if (err) reject(err);
				else resolve(data);
			}
		);
	});
};

// Monitor multiple pages
const urls = ['https://example.com', 'https://example.com/products', 'https://example.com/checkout'];

urls.forEach(async (url) => {
	try {
		const result = await runTest(url);
		console.log(`Performance results for ${url}:`, result);
	} catch (error) {
		console.error(`Error testing ${url}:`, error);
	}
});
```

---

## Best Practices Checklist

### ✅ Loading Performance

- [ ] Implement code splitting for routes and components
- [ ] Use lazy loading for images and non-critical resources
- [ ] Optimize images (format, size, responsive)
- [ ] Minimize and compress CSS/JS files
- [ ] Use CDN for static assets
- [ ] Implement proper caching strategies
- [ ] Optimize web fonts loading
- [ ] Remove unused code (tree shaking)

### ✅ Runtime Performance

- [ ] Minimize DOM manipulations
- [ ] Use efficient state management
- [ ] Implement virtualization for large lists
- [ ] Avoid memory leaks (event listeners, timers)
- [ ] Optimize animations (use transform/opacity)
- [ ] Debounce/throttle expensive operations
- [ ] Use Web Workers for heavy computations

### ✅ Network Optimization

- [ ] Minimize HTTP requests
- [ ] Use HTTP/2 or HTTP/3
- [ ] Implement resource hints (preload, prefetch)
- [ ] Optimize API responses (pagination, caching)
- [ ] Use service workers for offline functionality
- [ ] Implement proper error handling and retries

### ✅ Framework-Specific

#### React

- [ ] Use React.memo, useMemo, useCallback appropriately
- [ ] Implement proper key props for lists
- [ ] Use Suspense for code splitting
- [ ] Optimize Context usage
- [ ] Profile with React DevTools

#### Angular

- [ ] Use OnPush change detection strategy
- [ ] Implement trackBy functions for \*ngFor
- [ ] Lazy load modules and components
- [ ] Use Angular Universal for SSR
- [ ] Optimize with Angular CLI build flags

#### Next.js

- [ ] Choose appropriate rendering strategy (SSG/SSR/ISR)
- [ ] Use next/image for image optimization
- [ ] Optimize script loading with next/script
- [ ] Implement proper caching headers
- [ ] Monitor with built-in analytics

### ✅ Monitoring & Testing

- [ ] Set up performance monitoring (RUM)
- [ ] Implement synthetic monitoring
- [ ] Use Lighthouse CI in deployment pipeline
- [ ] Monitor Core Web Vitals
- [ ] Set performance budgets
- [ ] Regular performance audits

### ✅ Accessibility & Performance

- [ ] Ensure fast loading for screen readers
- [ ] Implement proper focus management
- [ ] Use semantic HTML for better parsing
- [ ] Optimize for keyboard navigation
- [ ] Test with reduced motion preferences

---

## Tools & Resources

### Build Tools

- **Vite**: Fast build tool with hot module replacement
- **Webpack**: Mature bundler with extensive plugin ecosystem
- **esbuild**: Extremely fast JavaScript bundler
- **Rollup**: Optimized for libraries and tree shaking
- **Parcel**: Zero-configuration build tool

### Analysis Tools

- **Bundlephobia**: Analyze npm package sizes
- **Source Map Explorer**: Visualize bundle composition
- **webpack-bundle-analyzer**: Interactive bundle analysis
- **Chrome DevTools**: Built-in performance profiling
- **React DevTools Profiler**: React-specific performance analysis

### Monitoring Tools

- **Lighthouse**: Google's performance auditing tool
- **PageSpeed Insights**: Google's performance analysis service
- **WebPageTest**: Comprehensive performance testing
- **Sentry**: Error tracking and performance monitoring
- **Datadog**: Full-stack monitoring and analytics
- **LogRocket**: Session replay and performance monitoring

### Performance Libraries

- **web-vitals**: Google's Core Web Vitals library
- **react-window**: Efficient list virtualization for React
- **react-virtualized**: Feature-rich virtualization library
- **intersection-observer-polyfill**: Polyfill for older browsers
- **workbox**: Google's service worker library

### Framework Resources

- **React**: [react.dev](https://react.dev) - Official React documentation
- **Angular**: [angular.io](https://angular.io) - Official Angular documentation
- **Next.js**: [nextjs.org](https://nextjs.org) - Official Next.js documentation
- **Vue.js**: [vuejs.org](https://vuejs.org) - Official Vue.js documentation

### Performance Guides

- **Web.dev**: Google's web development best practices
- **MDN Performance**: Mozilla's performance documentation
- **Core Web Vitals**: Google's user experience metrics guide
- **HTTP Archive**: Web performance statistics and trends

---

## Conclusion

Frontend performance optimization is not a one-time task but an ongoing process that requires continuous attention and measurement. The techniques and strategies outlined in this guide provide a comprehensive foundation for building fast, efficient web applications.

### Key Takeaways

1. **Performance is a Feature**: Treat performance as a core feature, not an afterthought
2. **Measure First**: Always measure before optimizing to identify real bottlenecks
3. **User-Centric Metrics**: Focus on metrics that matter to users (Core Web Vitals)
4. **Progressive Enhancement**: Build fast by default, then enhance
5. **Framework-Specific Optimization**: Leverage framework-specific optimizations
6. **Continuous Monitoring**: Implement monitoring to catch regressions early

### Trade-offs to Consider

#### Developer Experience vs Performance

- **Bundle Size vs Development Speed**: Larger bundles may be easier to develop but slower to load
- **Build Time vs Runtime Performance**: More aggressive optimizations may slow build times
- **Code Complexity vs Performance Gains**: Some optimizations may make code harder to maintain

#### Performance vs Features

- **Functionality vs Speed**: Sometimes features need to be simplified for better performance
- **Rich Interactions vs Loading Speed**: Heavy animations may impact performance
- **Real-time Features vs Efficiency**: WebSockets and real-time updates can impact performance

### The Performance-First Mindset

Adopting a performance-first mindset means:

1. **Design with Performance in Mind**: Consider performance implications during design
2. **Set Performance Budgets**: Define limits for bundle sizes, load times, and metrics
3. **Automate Performance Testing**: Include performance tests in CI/CD pipelines
4. **Educate the Team**: Ensure all team members understand performance best practices
5. **Regular Audits**: Conduct regular performance audits and optimizations

### Continuous Optimization Process

1. **Baseline Measurement**: Establish current performance metrics
2. **Identify Bottlenecks**: Use profiling tools to find performance issues
3. **Implement Optimizations**: Apply appropriate optimization techniques
4. **Measure Impact**: Verify that optimizations improve performance
5. **Monitor Continuously**: Set up monitoring to catch regressions
6. **Iterate**: Repeat the process regularly

Remember that performance optimization is a journey, not a destination. As your application grows and evolves, new performance challenges will emerge. By following the practices outlined in this guide and maintaining a performance-conscious development culture, you'll be well-equipped to build fast, efficient, and user-friendly web applications.

The investment in performance optimization pays dividends in user satisfaction, search engine rankings, conversion rates, and overall business success. Start with the fundamentals, measure your progress, and continuously iterate toward better performance.
