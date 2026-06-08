# CRITICAL QUESTIONS - PART 1
## Questions That Need Answers From You

**Generated:** 2026-06-08  
**Purpose:** Get clarity on design decisions  
**For:** Cross-AI validation and decision-making

---

## SECTION A: FOUNDATIONAL GOVERNANCE

### Question A.1: HMAC Key Rotation
**Current State:** All systems share root secret  
**Problem:** Security risk if root is compromised  
**Decision Needed:** 

How often should HMAC keys rotate?
- Option 1: Every 24 hours (daily)
- Option 2: Every 7 days (weekly)
- Option 3: Every request (most secure, most overhead)
- Option 4: Only when you manually trigger it
- Option 5: Other schedule?

**Impact:** Affects system performance and security level

---

### Question A.2: Human-Signed Audits (VAA)
**Current State:** VAA requires human signature every 100 entries  
**Problem:** Need to know HOW you want to sign  
**Decision Needed:**

What method do you prefer for signing VAA challenges?
- Option 1: Paste a SHA-256 hash you generate manually
- Option 2: Physical fingerprint scan on Android device
- Option 3: Biometric (face/voice recognition)
- Option 4: One-time password (OTP) system
- Option 5: Physical security key (USB device)
- Option 6: Other?

**Impact:** Affects security and usability trade-off

---

### Question A.3: Vault Encryption Keys
**Current State:** Encryption keys are simulated  
**Problem:** Need real keys to secure the system  
**Decision Needed:**

Do you have existing encryption keys (private/public) or should we generate new ones?
- If existing: Where are they stored?
- If new: Should we use RSA-2048, RSA-4096, or Ed25519?

**Impact:** Without real keys, security is theoretical

---

## SECTION B: CORE ENGINE LOGIC - THE 20 SYSTEMS

### Question B.1: Atlas_Mapper - What Should It Map?
**Current State:** Atlas_Mapper is a placeholder  
**Problem:** Don't know what "mapping" means for your system  
**Decision Needed:**

What should Atlas_Mapper actually do?
- Option A: Map file system topology (all folders and files)
- Option B: Map system dependencies (which system calls which)
- Option C: Map semantic relationships (how concepts connect)
- Option D: Map network topology (which systems can reach which)
- Option E: All of the above?
- Option F: Something else entirely?

**Impact:** Drives entire implementation of dependency graph system

---

### Question B.2: Conductor_Engine - System Hand-offs
**Current State:** Conductor_Engine is placeholder  
**Problem:** Don't know data schema for passing outputs between systems  
**Decision Needed:**

When System A finishes and passes control to System B:
- What format should the data be in? (JSON? Binary? Raw?)
- What metadata should travel with it? (Session ID? Timestamp? Both?)
- Should System B validate the input before accepting it?
- Should there be a timeout if System A doesn't finish?

**Impact:** Affects entire workflow orchestration system

---

### Question B.3: Synthesis_Engine - Consolidation Rules
**Current State:** Synthesis_Engine is placeholder  
**Problem:** Don't know consolidation priorities  
**Decision Needed:**

When Synthesis_Engine merges multiple outputs, what's the priority?
- Prioritize timestamps (newest data wins)?
- Prioritize hash integrity (most verified data wins)?
- Prioritize Resonance Score (healthiest system wins)?
- Weighted voting (each system gets a weight)?
- Weighted voting - how are weights assigned?

**Impact:** Affects consensus algorithm

