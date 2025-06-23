
### **Purpose**

Organizations must protect data to ensure privacy, maintain trust, and meet compliance. Microsoft Purview enables this through **sensitivity labels** and **label policies** that apply protection without disrupting collaboration.

---

### **1. Sensitivity Labels**

**What they do:**
Sensitivity labels classify and protect content (emails, documents, sites) using persistent metadata, even as the content moves or is shared.

**Key features:**

* **Customizable:** Labels like *Personal, Confidential, Highly Confidential* can be created.
* **Clear-text metadata:** Readable by third-party tools and services.
* **Persistent:** Stays with the content throughout its lifecycle.
* **Single-label policy:** Only one label per item at a time.

**Labels can be configured to:**

* **Encrypt** emails and/or documents.
* **Mark content** (headers, footers, watermarks).
* **Auto-label** or recommend labels based on detected sensitive content.
* **Protect containers** (SharePoint sites, Teams, groups) by managing access.
* **Support third-party apps** via the Microsoft Purview Information Protection SDK.
* **Classify without protection**, for tracking and reporting only.

---

### **2. Label Policies**

**Purpose:**
Label policies publish sensitivity labels to specific users or groups so they can apply them in Office apps (Outlook, Word, Excel, etc.).

**Key capabilities:**

* **Target users/groups**: Labels can be shown to only certain people (via Microsoft Entra ID).
* **Apply default labels**: Automatically assigns a label to all new content.
* **Mandatory labeling**: Requires a label before users can save/send content.
* **Justification on label change**: Users must explain if they remove or downgrade a label.
* **Custom help links**: Provides guidance on label usage for users.

Once a label is applied, **its protections (encryption, access control, etc.) are enforced automatically**.

---

### **Summary**

Microsoft Purview enables **enterprise-grade data protection** by allowing organizations to:

* **Classify** and **label sensitive content**
* **Apply encryption and content marking**
* **Control label visibility and enforce usage policies**

This ensures secure data handling while supporting productivity and regulatory compliance.

