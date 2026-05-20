# 🚀 LexiMind - Quick Reference Guide

## 🔥 Critical Fixes Applied

### 1. Analysis Timeout
```typescript
// src/lib/leximind.functions.ts
const ANALYSIS_TIMEOUT_MS = 45_000; // Was 10_000
```
**Why:** Complex judgments need more time to analyze

### 2. Text Context
```typescript
// src/lib/leximind.functions.ts
const ENHANCEMENT_TEXT_LIMIT = 12_000; // Was 8_000
```
**Why:** More context = better analysis quality

### 3. Retry Logic
```typescript
// src/lib/leximind.functions.ts
retries: 1, // Was 0
// With exponential backoff: 1s, 2s, 3s
```
**Why:** Automatic recovery from transient failures

### 4. Error Handling
```typescript
// src/lib/pdf.ts
try {
  // Extract page
} catch (pageError) {
  console.warn(`Failed page ${i}`);
  continue; // Don't crash entire extraction
}
```
**Why:** Partial success better than complete failure

### 5. User Feedback
```typescript
// src/routes/_authenticated/upload.tsx
toast.info("Extracting text...");
toast.success("Complete!");
```
**Why:** Users need to know what's happening

---

## 📊 Performance Targets

| Operation | Target Time | Success Rate |
|-----------|-------------|--------------|
| PDF Extract | 2-5s | 98% |
| Instant Analysis | 5-10s | 95% |
| AI Enhancement | 30-60s | 90% |
| Similar Cases | 10-15s | 85% |

---

## 🐛 Common Issues & Solutions

### Issue: "Analysis timeout"
**Solution:** Already fixed - timeout increased to 45s

### Issue: "PDF extraction failed"
**Solution:** Check if PDF is text-based (not scanned)

### Issue: "No progress indication"
**Solution:** Already fixed - toast notifications added

### Issue: "Duplicate analysis runs"
**Solution:** Use `analysisQueue` to prevent duplicates

---

## 🔧 Key Configuration

### Environment Variables
```bash
LOVABLE_API_KEY=your_key          # Required for AI
SUPABASE_URL=your_url             # Required for DB
SUPABASE_PUBLISHABLE_KEY=your_key # Required for auth
```

### Timeouts
```typescript
ANALYSIS_TIMEOUT_MS = 45_000      // AI analysis
CHAT_CONTEXT_LIMIT = 22_000       // Chat context
ENHANCEMENT_TEXT_LIMIT = 12_000   // AI enhancement
```

---

## 📁 File Structure

```
src/
├── lib/
│   ├── leximind.functions.ts  ← AI analysis logic
│   ├── pdf.ts                 ← PDF extraction
│   └── analysis-queue.ts      ← Prevent duplicates (NEW)
├── routes/
│   ├── _authenticated/
│   │   ├── case.$id.tsx       ← Case detail page
│   │   ├── upload.tsx         ← Upload page
│   │   └── dashboard.tsx      ← Dashboard
│   └── __root.tsx             ← Root layout
└── integrations/
    └── supabase/              ← Database client
```

---

## 🧪 Testing Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Run linter
npm run lint

# Format code
npm run format
```

---

## 📝 Code Snippets

### Prevent Duplicate Analysis
```typescript
import { analysisQueue } from '@/lib/analysis-queue';

if (analysisQueue.markRunning(caseId)) {
  try {
    await analyze({ data: { caseId } });
    analysisQueue.markCompleted(caseId);
  } catch (error) {
    analysisQueue.markFailed(caseId);
  }
}
```

### Show Progress
```typescript
toast.info("Starting operation...");
try {
  const result = await operation();
  toast.success("Operation complete!");
  return result;
} catch (error) {
  toast.error(getErrorMessage(error));
  throw error;
}
```

### Handle PDF Extraction
```typescript
try {
  const text = await extractPdfText(file);
  if (text.length < 50) {
    throw new Error("Insufficient text extracted");
  }
  return text;
} catch (error) {
  if (error.message.includes("No text")) {
    toast.error("PDF appears to be scanned");
  } else {
    toast.error("Failed to extract text");
  }
  throw error;
}
```

---

## 🚨 Important Notes

1. **Always use toast notifications** for user feedback
2. **Always log errors** to console for debugging
3. **Always validate input** before processing
4. **Always handle errors gracefully** - no crashes
5. **Always check queue** before starting analysis

---

## 📞 Quick Troubleshooting

### Analysis Not Starting
1. Check `analysisQueue.isRunning(caseId)`
2. Check AI credit balance
3. Check network connection
4. Check browser console

### PDF Upload Failing
1. Check file size (< 20MB)
2. Check file type (PDF only)
3. Check if text-based (not scanned)
4. Check browser console

### Slow Performance
1. Check network speed
2. Check AI service status
3. Check document size
4. Check browser memory

---

## 🎯 Best Practices

### Error Handling
```typescript
// ✅ Good
try {
  await operation();
} catch (error) {
  console.error("Context:", error);
  toast.error(userMessage);
  // Graceful fallback
}

// ❌ Bad
await operation(); // No error handling
```

### User Feedback
```typescript
// ✅ Good
toast.info("Starting...");
const result = await operation();
toast.success("Done!");

// ❌ Bad
await operation(); // Silent operation
```

### Async Operations
```typescript
// ✅ Good
const timer = setTimeout(() => {
  operation().catch(handleError);
}, 1000);
return () => clearTimeout(timer);

// ❌ Bad
setTimeout(() => {
  operation(); // No cleanup
}, 1000);
```

---

## 📚 Documentation Files

- `PERFORMANCE_FIXES.md` - Detailed performance optimizations
- `BUG_FIXES_REPORT.md` - Complete bug analysis
- `IMPROVEMENTS_SUMMARY.md` - All improvements overview
- `QUICK_REFERENCE.md` - This file

---

## ✅ Deployment Checklist

- [ ] All environment variables set
- [ ] Supabase configured
- [ ] AI credits available
- [ ] Test with sample PDF
- [ ] Check browser console
- [ ] Verify toast notifications
- [ ] Test error scenarios
- [ ] Monitor performance

---

**Quick Start:**
1. Set environment variables
2. Run `npm install`
3. Run `npm run dev`
4. Upload a test PDF
5. Monitor console for errors

**Need Help?**
- Check browser console first
- Review error messages
- Check documentation files
- Test with smaller document

---

**Last Updated:** May 20, 2026  
**Version:** 1.0.0
