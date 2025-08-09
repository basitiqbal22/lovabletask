## Overview

This document captures several issues that were detected and fixed in the  
Lead Management & Scheduling App.

---

### 1. AI Output Using Wrong Choice

**File**: `src/services/aiHandler.ts`  
**Severity**: Critical  
**Status**: Fixed

#### Observed Behavior

Instead of the expected AI-generated response, the system often served a fallback message.

#### Root Reason

The implementation pulled `choices[1]` from the API response array rather than the intended `choices[0]`.

#### Resolution

Adjusted the index to `[0]` to retrieve the correct AI output consistently.

#### Key Outcomes

- ✅ Accurate responses from the AI engine
- ✅ Minimal fallback usage
- ✅ Better conversational quality

---

### 2. Router Deprecation Logs

**File**: `src/routes/routerConfig.ts`  
**Severity**: Minor  
**Status**: Fixed

#### Observed Behavior

Console displayed repetitive warnings related to React Router v7.

#### Root Reason

Two “future flags” required for v7 compatibility were absent from the configuration.

#### Resolution

Added `startTransition` and `relativeSplatPath` flags to align with v7 standards.

#### Key Outcomes

- ✅ No warning clutter in the console
- ✅ Ready for future Router updates

---

### 3. Lost Industry Field

**File**: `src/types/Lead.ts`  
**Severity**: Critical  
**Status**: Fixed

#### Observed Behavior

Leads submitted with an industry value were missing that field in the stored data.

#### Root Reason

The `Lead` interface lacked the `industry` property after a form update introduced it.

#### Resolution

Extended the interface definition to include the missing property.

#### Key Outcomes

- ✅ Complete data retention
- ✅ Accurate backend reporting
- ✅ Better integrity between UI and database

---

### 4. No Lead Persistence

**File**: `src/services/databaseService.ts`  
**Severity**: Major  
**Status**: Fixed

#### Observed Behavior

All leads vanished after refreshing the browser page.

#### Root Reason

The submission process saved data locally but never inserted it into the Supabase database.

#### Resolution

Added a database insert step immediately following form submission.

#### Key Outcomes

- ✅ Leads are now stored permanently
- ✅ Eliminated accidental data loss
- ✅ More dependable backend storage

---

### 5. Duplicate Confirmation Emails

**File**: `src/services/emailService.ts`  
**Severity**: Critical  
**Status**: Fixed

#### Observed Behavior

Users were receiving two identical confirmation emails for the same submission.

#### Root Reason

The send-email function was invoked in multiple parts of the code without coordination.

#### Resolution

Removed the redundant call and implemented a single trigger path.

#### Key Outcomes

- ✅ Only one confirmation email per lead
- ✅ Reduced email costs
- ✅ Lowered spam detection risk
