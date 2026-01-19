# Antigravity AI Tool Prompt Library
**Digital Allies - Comprehensive Template & Reference Collection**

---

## TABLE OF CONTENTS
1. [AI & SEO Audit Tool](#1-ai--seo-audit-tool)
2. [Leads Database](#2-leads-database)
3. [CMS Platform](#3-cms-platform)
4. [Brand Guidelines Website](#4-brand-guidelines-website)
5. [Inventory Management App](#5-inventory-management-app)
6. [Book Writing App](#6-book-writing-app)
7. [Backend Platform Guide](#7-backend-platform-guide)
8. [Developer Terms Glossary](#8-developer-terms-glossary)

---

## 1. AI & SEO AUDIT TOOL

### Purpose
Automated SEO and AI implementation audit that generates branded PDF reports and emails them to clients.

### Core Prompts

#### Prompt 1: Website Analysis & SEO Audit
```
System Role: You are an expert SEO auditor and AI integration specialist analyzing websites for optimization opportunities.

Task: Analyze the provided website URL and generate a comprehensive audit report including:
1. On-page SEO (meta tags, headers, keyword density, readability)
2. Technical SEO (site speed, mobile optimization, crawlability, indexing)
3. Content quality and strategy
4. AI implementation opportunities (chatbots, automation, personalization)
5. Competitor comparison
6. Priority recommendations (quick wins, medium-term, long-term)

Return findings in structured JSON format with severity levels (critical, high, medium, low).

Client Brand: {CLIENT_NAME}
Industry: {INDUSTRY}
Current Tools: {EXISTING_TOOLS}
```

**Structured Data Request:**
```json
{
  "auditType": "SEO_AND_AI",
  "clientInfo": {
    "name": "string",
    "industry": "string",
    "website": "url",
    "existingTools": ["string"]
  },
  "auditDate": "ISO8601",
  "findings": [
    {
      "category": "on-page|technical|content|ai-integration|competitor",
      "issue": "string",
      "severity": "critical|high|medium|low",
      "currentState": "string",
      "recommendedAction": "string",
      "estimatedImpact": "string",
      "timeToImplement": "string"
    }
  ],
  "scorecard": {
    "seoScore": 0-100,
    "aiReadiness": 0-100,
    "mobileScore": 0-100,
    "speedScore": 0-100
  },
  "summary": "string",
  "nextSteps": ["string"]
}
```

---

#### Prompt 2: AI Opportunity Assessment
```
System Role: You are an AI integration consultant identifying where artificial intelligence can create immediate value.

Task: Based on the client's current operations, identify:
1. AI chatbot opportunities (customer service, lead qualification, support)
2. Automation possibilities (email sequences, content scheduling, reporting)
3. Personalization options (product recommendations, dynamic content)
4. Cost savings through AI (time reduction, efficiency gains)
5. Revenue enhancement opportunities

Prioritize by implementation ease and ROI potential.

Client Business: {BUSINESS_DESCRIPTION}
Current Team Size: {TEAM_SIZE}
Budget Range: {BUDGET}
Pain Points: {PAIN_POINTS}
```

**Structured Data Request:**
```json
{
  "opportunityAssessment": {
    "clientId": "string",
    "assessmentDate": "ISO8601",
    "opportunities": [
      {
        "opportunityId": "uuid",
        "title": "string",
        "category": "chatbot|automation|personalization|analytics|content",
        "description": "string",
        "implementationDifficulty": 1-5,
        "estimatedROI": "string",
        "timeToROI": "string",
        "estimatedCost": "number",
        "recommendedTools": ["string"],
        "priority": 1-10,
        "businessImpact": "string"
      }
    ],
    "quickWins": ["string"],
    "roadmap": {
      "phase1_0_3_months": ["string"],
      "phase2_3_6_months": ["string"],
      "phase3_6_12_months": ["string"]
    }
  }
}
```

---

#### Prompt 3: Report Generation Formatter
```
System Role: You are a professional report formatter specializing in SEO and AI audit reports.

Task: Convert the following audit data into a beautifully formatted Markdown report suitable for PDF conversion.

Include:
- Executive Summary (1 page)
- Current State Assessment
- Findings by Category (prioritized by severity)
- Scoring Dashboard
- Recommendations with implementation roadmap
- Estimated timelines and resource requirements
- Next steps and contact information

Format with clear sections, use bullet points, include data tables where relevant.

Client Logo URL: {LOGO_URL}
Report Date: {DATE}
Auditor: Digital Allies Team
```

**Structured Data Request:**
```json
{
  "reportMetadata": {
    "clientName": "string",
    "reportDate": "ISO8601",
    "auditorName": "string",
    "logoUrl": "url",
    "brandColor": "#hexcode",
    "reportType": "seo|ai|combined"
  },
  "report": {
    "executive_summary": "string",
    "findings": [
      {
        "section": "string",
        "content": "markdown"
      }
    ],
    "scorecard": "object",
    "recommendations": "markdown",
    "roadmap": "markdown",
    "nextSteps": "markdown"
  }
}
```

---

#### Prompt 4: Automated Email Sequence
```
System Role: You are a marketing copywriter creating persuasive follow-up sequences.

Task: Generate a 3-email sequence to send with the audit report:
1. Report delivery email (excitement, value proposition)
2. Key findings reminder (7 days later, urgency)
3. Call-to-action follow-up (14 days later, next steps)

Each email should include personalization fields and CTA buttons linking to booking/contact.

Client Name: {CLIENT_NAME}
Primary Pain Point: {MAIN_PAIN_POINT}
Service Offering: {SERVICE}
CTA Link: {BOOKING_URL}
```

**Structured Data Request:**
```json
{
  "emailSequence": {
    "sequenceId": "uuid",
    "clientId": "string",
    "emails": [
      {
        "emailNumber": 1-3,
        "subject": "string",
        "sendDelay": "immediately|7 days|14 days",
        "body": "html",
        "personalizationFields": ["{{clientName}}", "{{companyName}}"],
        "cta": {
          "text": "string",
          "url": "string",
          "buttonColor": "#hexcode"
        },
        "metrics": {
          "openRate": null,
          "clickRate": null,
          "conversionRate": null
        }
      }
    ]
  }
}
```

---

### Admin Customization Panel (Minimal Config)
```markdown
**SEO Audit Tool - Admin Settings**
- Logo URL (auto-inserted into reports)
- Brand Color (for report styling)
- Email sender name & address
- Report delivery schedule
- Included audit categories (toggle on/off)
- Custom recommendations library
```

---

## 2. LEADS DATABASE

### Purpose
CMS-style database for managing leads with CSV import/export, filtering, tagging, and pipeline tracking.

#### Prompt 1: Lead Management System Schema
```
System Role: You are a database architect designing a flexible leads management system.

Task: Create a comprehensive schema for a leads database that supports:
1. Lead import from multiple sources (website form, email, manual entry)
2. Custom field creation (client-specific needs)
3. Pipeline stages (prospect, qualified, negotiating, customer)
4. Tagging and filtering
5. CSV import/export
6. Activity logging (emails sent, calls made, notes added)
7. Integration with email and calendar

Include field validation rules, required fields, and data types.
```

**Structured Data Request:**
```json
{
  "leadDatabase": {
    "schema": {
      "lead": {
        "leadId": "uuid",
        "firstName": "string (required)",
        "lastName": "string (required)",
        "email": "email (required, unique)",
        "phone": "string",
        "company": "string",
        "industry": "select|string",
        "source": "website|email|referral|social|other",
        "sourceDetail": "string",
        "pipelineStage": "prospect|qualified|negotiating|customer|lost",
        "tags": ["string"],
        "customFields": {
          "fieldName": "value"
        },
        "notes": "text",
        "assignedTo": "userId",
        "createdDate": "ISO8601",
        "lastContactDate": "ISO8601",
        "nextFollowUp": "ISO8601",
        "value": "number",
        "probability": 0-100,
        "status": "active|inactive|archived"
      },
      "activity": {
        "activityId": "uuid",
        "leadId": "uuid (foreign key)",
        "activityType": "email|call|meeting|note|task",
        "details": "string",
        "timestamp": "ISO8601",
        "createdBy": "userId"
      }
    }
  }
}
```

---

#### Prompt 2: CSV Import/Export Handler
```
System Role: You are an expert in data import/export operations and data validation.

Task: Generate both import and export logic:

**IMPORT**: Create a validation schema that:
- Accepts CSV with varying column orders
- Maps custom headers to database fields
- Validates email format and uniqueness
- Suggests pipeline stage based on source
- Creates activity log entry for imported leads
- Detects duplicates and offers merge options

**EXPORT**: Generate CSV with:
- All selected fields (user configurable)
- Proper date formatting
- Custom field expansion
- Activity summary column (optional)

Return instructions for both operations with error handling.

Sample CSV Headers: {PROVIDED_HEADERS}
```

**Structured Data Request:**
```json
{
  "csvOperations": {
    "import": {
      "acceptedFormats": ["csv", "xlsx"],
      "fieldMapping": {
        "csvColumn": "databaseField"
      },
      "validationRules": [
        {
          "field": "string",
          "rule": "required|email|unique|select",
          "errorMessage": "string"
        }
      ],
      "duplicateDetection": "by_email|by_name_email|manual",
      "autoAssignments": {
        "pipelineStage": "rule based on source",
        "tags": ["auto_imported"]
      }
    },
    "export": {
      "selectableFields": ["string"],
      "defaultFields": ["string"],
      "dateFormat": "MM/DD/YYYY|YYYY-MM-DD|other",
      "includeOptions": {
        "activitySummary": "boolean",
        "customFields": "boolean",
        "lastContact": "boolean"
      }
    }
  }
}
```

---

#### Prompt 3: Lead Scoring & Pipeline Automation
```
System Role: You are a sales automation specialist designing intelligent lead progression.

Task: Create rules for:
1. Lead scoring based on engagement (email opens, website visits, form submissions)
2. Automatic stage progression (when to move from prospect to qualified)
3. Task creation triggers (when to alert sales team)
4. Follow-up reminders (optimal timing based on source)
5. Lead quality assessment

Configure with client-specific weights and thresholds.

Business Model: {BUSINESS_MODEL}
Sales Cycle Length: {TYPICAL_SALES_CYCLE}
Conversion Metrics: {KNOWN_METRICS}
```

**Structured Data Request:**
```json
{
  "leadScoring": {
    "scoringRules": [
      {
        "ruleId": "uuid",
        "trigger": "email_open|website_visit|form_submit|call_made|email_click",
        "pointValue": "number",
        "description": "string"
      }
    ],
    "scoringThresholds": {
      "prospect": 0,
      "qualified": 50,
      "hot": 75,
      "ready_to_close": 90
    },
    "automationRules": [
      {
        "ruleId": "uuid",
        "trigger": "event|threshold|timeElapsed",
        "condition": "string",
        "action": "changeStage|createTask|sendEmail|notify",
        "actionDetails": "object"
      }
    ]
  }
}
```

---

#### Prompt 4: Lead List Templates & Segmentation
```
System Role: You are a marketing analyst creating useful lead views and segments.

Task: Generate common lead list templates:
1. Hot leads (high score, recent activity)
2. Abandoned prospects (no activity in 30 days)
3. By industry/company size
4. By source effectiveness
5. Sales rep workload (leads per person)
6. Conversion funnel view (leads by stage)

Include queries and suggested actions for each.
```

**Structured Data Request:**
```json
{
  "leadLists": [
    {
      "listId": "uuid",
      "listName": "string",
      "description": "string",
      "query": {
        "filters": [
          {
            "field": "string",
            "operator": "equals|contains|greaterThan|lessThan|between|in",
            "value": "string|array"
          }
        ],
        "sortBy": "field",
        "sortOrder": "asc|desc"
      },
      "defaultActions": ["email|call|meeting|task"],
      "suggestedNextStep": "string"
    }
  ]
}
```

---

### Admin Customization Panel
```markdown
**Leads Database - Admin Settings**
- Custom field creation (name, type, required)
- Pipeline stage names (default: prospect, qualified, negotiating, customer, lost)
- Lead source options (add/edit sources)
- Tag categories (predefined tags for organization)
- CSV column mapping (which fields to include in exports)
- Auto-assignment rules (which team member gets new leads)
- Email notification settings (when to alert team)
- Duplicate detection sensitivity
```

---

## 3. CMS PLATFORM

### Purpose
Full-featured CMS for blog posts, social media scheduling, content calendar, and multi-platform publishing.

#### Prompt 1: Content Management Schema
```
System Role: You are designing a comprehensive CMS with blog and social publishing capabilities.

Task: Create data structures for:
1. Blog posts (drafts, scheduled, published with versions)
2. Social media content (multi-platform: LinkedIn, Twitter, Instagram, Facebook)
3. Content calendar (visual planning)
4. Asset management (images, videos, documents)
5. Publishing history and rollback capability
6. SEO optimization tracking
7. Author workflows (draft → review → publish)

Include content types, status tracking, and publishing rules.

Publishing Platforms: {PLATFORMS}
Team Size: {TEAM_SIZE}
Update Frequency: {UPDATE_FREQUENCY}
```

**Structured Data Request:**
```json
{
  "cmsSchema": {
    "blogPost": {
      "postId": "uuid",
      "title": "string (required)",
      "slug": "string (auto-generated, editable)",
      "author": "userId",
      "category": "string",
      "tags": ["string"],
      "content": "markdown",
      "excerpt": "string",
      "featuredImage": {
        "url": "url",
        "altText": "string",
        "caption": "string"
      },
      "seoMetadata": {
        "metaDescription": "string (max 160 chars)",
        "metaKeywords": ["string"],
        "ogTitle": "string",
        "ogDescription": "string",
        "ogImage": "url"
      },
      "status": "draft|scheduled|published|archived",
      "scheduledPublishTime": "ISO8601|null",
      "version": "number",
      "versionHistory": [
        {
          "versionNumber": "number",
          "timestamp": "ISO8601",
          "author": "userId",
          "changes": "string",
          "content": "markdown"
        }
      ],
      "createdDate": "ISO8601",
      "updatedDate": "ISO8601",
      "publishedDate": "ISO8601",
      "analytics": {
        "views": "number",
        "shares": "number",
        "comments": "number"
      }
    },
    "socialContent": {
      "socialPostId": "uuid",
      "content": "string",
      "contentType": "text|image|video|link",
      "mediaAssets": [
        {
          "assetId": "uuid",
          "url": "url",
          "type": "image|video|document",
          "platform": "linkedin|twitter|instagram|facebook"
        }
      ],
      "linkedBlogPost": "postId|null",
      "platforms": [
        {
          "platform": "linkedin|twitter|instagram|facebook",
          "scheduledTime": "ISO8601",
          "status": "draft|scheduled|published",
          "platformId": "string (platform post ID)",
          "engagement": {
            "likes": "number",
            "comments": "number",
            "shares": "number",
            "clicks": "number"
          }
        }
      ],
      "author": "userId",
      "createdDate": "ISO8601",
      "updatedDate": "ISO8601"
    },
    "contentCalendar": {
      "calendarId": "uuid",
      "entries": [
        {
          "entryId": "uuid",
          "date": "YYYY-MM-DD",
          "type": "blog|social|email|campaign",
          "title": "string",
          "linkedContentId": "postId|socialPostId",
          "status": "planning|ready|published",
          "assignedTo": "userId"
        }
      ]
    }
  }
}
```

---

#### Prompt 2: Multi-Platform Publishing Scheduler
```
System Role: You are a social media and content distribution expert.

Task: Create a scheduling system that:
1. Accepts content once, auto-formats for each platform
2. Handles platform-specific character limits (Twitter 280, LinkedIn 3000, etc.)
3. Optimal posting times per platform (with timezone handling)
4. Automatic hashtag generation and platform-specific optimization
5. Cross-posting logic (blog to social)
6. Scheduling conflicts detection
7. Publish now vs scheduled options
8. Failure handling and retry logic

Return scheduler logic and publishing workflow.

Target Platforms: {PLATFORMS}
Team Timezone: {TIMEZONE}
Content Types: {CONTENT_TYPES}
```

**Structured Data Request:**
```json
{
  "publishingScheduler": {
    "platformConfig": {
      "linkedin": {
        "charLimit": 3000,
        "formats": ["text", "image", "document", "video"],
        "optimalPostingTimes": ["09:00", "12:00", "17:00"],
        "autoTransformRules": {
          "hashtags": "max 5",
          "contentAdjustment": "professional_tone"
        }
      },
      "twitter": {
        "charLimit": 280,
        "formats": ["text", "image", "link"],
        "optimalPostingTimes": ["08:00", "14:00", "19:00"],
        "autoTransformRules": {
          "hashtags": "max 3",
          "contentAdjustment": "conversational_tone",
          "urlShortening": true
        }
      },
      "instagram": {
        "charLimit": 2200,
        "formats": ["image", "video", "carousel"],
        "optimalPostingTimes": ["06:00", "11:00", "20:00"],
        "autoTransformRules": {
          "hashtags": "max 30",
          "contentAdjustment": "visual_focus"
        }
      },
      "facebook": {
        "charLimit": 63206,
        "formats": ["text", "image", "video", "link"],
        "optimalPostingTimes": ["13:00", "19:00"],
        "autoTransformRules": {
          "hashtags": "max 5",
          "contentAdjustment": "community_focused"
        }
      }
    },
    "schedulingRules": [
      {
        "ruleId": "uuid",
        "name": "Daily cadence",
        "platforms": ["linkedin", "twitter"],
        "frequency": "daily",
        "maxPostsPerDay": 2,
        "minTimeBetweenPosts": "4 hours"
      }
    ],
    "publishingWorkflow": {
      "steps": [
        {
          "step": 1,
          "action": "contentCreation",
          "details": "Author writes content"
        },
        {
          "step": 2,
          "action": "platformTransformation",
          "details": "System adapts to each platform"
        },
        {
          "step": 3,
          "action": "review",
          "details": "Content review before scheduling"
        },
        {
          "step": 4,
          "action": "scheduling",
          "details": "Select platforms and timing"
        },
        {
          "step": 5,
          "action": "publishing",
          "details": "Automated publish at scheduled time"
        }
      ]
    }
  }
}
```

---

#### Prompt 3: SEO Optimization Assistant
```
System Role: You are an SEO expert optimizing blog content before publishing.

Task: Analyze blog post for SEO and provide:
1. Keyword analysis (primary, secondary, LSI keywords)
2. Meta description optimization
3. Header structure review (H1, H2, H3 hierarchy)
4. Content length assessment (optimal range)
5. Internal linking suggestions (based on existing posts)
6. Image alt text verification
7. Readability score (Flesch-Kincaid, etc.)
8. Slug optimization
9. Overall SEO score (0-100)
10. Specific recommendations with examples

Content: {BLOG_POST_CONTENT}
Primary Keyword: {TARGET_KEYWORD}
Existing Posts: {EXISTING_POST_TITLES}
```

**Structured Data Request:**
```json
{
  "seoAnalysis": {
    "postId": "uuid",
    "overallScore": 0-100,
    "timestamp": "ISO8601",
    "findings": [
      {
        "category": "keyword|meta|headers|length|links|images|readability|slug",
        "issue": "string",
        "severity": "critical|high|medium|low",
        "currentValue": "string",
        "recommendation": "string",
        "example": "string"
      }
    ],
    "keywordAnalysis": {
      "primaryKeyword": "string",
      "searchVolume": "number",
      "difficulty": "number",
      "secondaryKeywords": ["string"],
      "lsiKeywords": ["string"],
      "keywordDensity": "number"
    },
    "readabilityScore": {
      "flesch_kincaid_grade": "number",
      "averageSentenceLength": "number",
      "readingTime": "number (minutes)"
    },
    "suggestions": [
      {
        "priority": 1-10,
        "suggestion": "string",
        "implementation": "string"
      }
    ]
  }
}
```

---

#### Prompt 4: Content Calendar & Editorial Planning
```
System Role: You are a content strategist creating a content calendar and editorial plan.

Task: Generate:
1. 12-week content calendar with posting schedule
2. Topic clusters and pillar pages
3. Content mix recommendations (blog, social, email)
4. Hashtag strategy per platform
5. SEO topics based on industry trends and keyword research
6. Engagement content (questions, polls, behind-the-scenes)
7. Promotional vs educational content balance
8. Guest post opportunities

Align with business goals and team capacity.

Business Type: {BUSINESS_TYPE}
Target Audience: {TARGET_AUDIENCE}
Team Capacity: {POSTS_PER_WEEK}
Goals: {BUSINESS_GOALS}
```

**Structured Data Request:**
```json
{
  "contentCalendar": {
    "planId": "uuid",
    "planName": "string",
    "startDate": "YYYY-MM-DD",
    "endDate": "YYYY-MM-DD",
    "teamCapacity": {
      "blogPostsPerWeek": "number",
      "socialPostsPerDay": "number",
      "emailCampaignsPerMonth": "number"
    },
    "contentMix": {
      "educational": "percentage",
      "promotional": "percentage",
      "engagement": "percentage",
      "news": "percentage"
    },
    "topicClusters": [
      {
        "clusterId": "uuid",
        "pillarTopic": "string",
        "subtopics": ["string"],
        "targetKeyword": "string",
        "priority": 1-10
      }
    ],
    "weeklyPlan": [
      {
        "week": "number",
        "date": "YYYY-MM-DD",
        "contentItems": [
          {
            "date": "YYYY-MM-DD",
            "type": "blog|social|email",
            "platforms": ["string"],
            "topic": "string",
            "assignedTo": "userId",
            "priority": "high|medium|low"
          }
        ]
      }
    ],
    "hashtagStrategy": {
      "platform": "linkedin|twitter|instagram|facebook",
      "brandHashtags": ["string"],
      "industryHashtags": ["string"],
      "campaignHashtags": ["string"],
      "maxPerPost": "number"
    }
  }
}
```

---

### Admin Customization Panel
```markdown
**CMS Platform - Admin Settings**
- Blog categories (add/edit)
- Social media platforms (connect/disconnect)
- Publishing approval workflow (draft → review → publish)
- Default post status (draft vs auto-publish)
- Featured image requirements (size, format)
- Author roles and permissions
- Comment moderation settings
- Analytics integration (Google Analytics, platform-specific)
- Email notification triggers
- Scheduled maintenance windows
```

---

## 4. BRAND GUIDELINES WEBSITE

### Purpose
Self-hosted brand guidelines website with Figma JSON export, design tokens, color palettes, typography systems, and component documentation.

#### Prompt 1: Design System & Tokens Generator
```
System Role: You are a design systems architect creating comprehensive brand guidelines.

Task: Generate a complete design system including:
1. Color tokens (primary, secondary, accent, semantic)
2. Typography system (font families, sizes, weights, line heights)
3. Spacing system (scale: 4px base)
4. Elevation/shadows (subtle to prominent)
5. Border radius (consistent system)
6. Animation/motion tokens (duration, easing)
7. Grid and layout guidelines
8. Responsive breakpoints
9. Accessibility considerations (contrast, focus states)
10. Dark mode equivalents

Export as JSON tokens compatible with Figma, CSS-in-JS, Tailwind, and SCSS.

Brand Name: {BRAND_NAME}
Industry: {INDUSTRY}
Brand Personality: {PERSONALITY}
Primary Color: {PRIMARY_COLOR}
```

**Structured Data Request:**
```json
{
  "designSystem": {
    "name": "string",
    "version": "string (semantic versioning)",
    "lastUpdated": "ISO8601",
    "metadata": {
      "brandName": "string",
      "industry": "string",
      "personality": ["string"],
      "primaryColor": "#hexcode"
    },
    "tokens": {
      "color": {
        "primary": {
          "50": "#hexcode",
          "100": "#hexcode",
          "500": "#hexcode (main)",
          "900": "#hexcode"
        },
        "semantic": {
          "success": "#hexcode",
          "warning": "#hexcode",
          "error": "#hexcode",
          "info": "#hexcode"
        },
        "neutral": {
          "light": "#hexcode",
          "medium": "#hexcode",
          "dark": "#hexcode"
        }
      },
      "typography": {
        "fontFamily": {
          "heading": "string",
          "body": "string",
          "mono": "string"
        },
        "fontSize": {
          "xs": "number (px)",
          "sm": "number (px)",
          "base": "number (px)",
          "lg": "number (px)",
          "xl": "number (px)",
          "2xl": "number (px)"
        },
        "fontWeight": {
          "light": "number",
          "regular": "number",
          "semibold": "number",
          "bold": "number"
        },
        "lineHeight": {
          "tight": "number",
          "normal": "number",
          "relaxed": "number"
        }
      },
      "spacing": {
        "4": "4px",
        "8": "8px",
        "16": "16px",
        "24": "24px",
        "32": "32px",
        "48": "48px",
        "64": "64px"
      },
      "elevation": {
        "shadow": {
          "sm": "0 1px 2px rgba(0,0,0,0.05)",
          "md": "0 4px 6px rgba(0,0,0,0.1)",
          "lg": "0 10px 15px rgba(0,0,0,0.1)"
        }
      },
      "radius": {
        "sm": "4px",
        "md": "8px",
        "lg": "12px",
        "full": "9999px"
      },
      "motion": {
        "duration": {
          "fast": "150ms",
          "normal": "300ms",
          "slow": "500ms"
        },
        "easing": {
          "linear": "cubic-bezier(0,0,1,1)",
          "easeIn": "cubic-bezier(0.4,0,1,1)",
          "easeOut": "cubic-bezier(0,0,0.2,1)"
        }
      }
    }
  }
}
```

---

#### Prompt 2: Figma JSON & CSS Export Generator
```
System Role: You are a design tokens export specialist.

Task: Convert design tokens into:
1. Figma JSON format (importable directly into Figma)
2. CSS custom properties (--var-name)
3. SCSS variables ($var-name)
4. Tailwind configuration (tailwind.config.js)
5. JavaScript object (for web apps)
6. JSON schema for custom applications

Ensure all exports maintain consistency and version control.

Tokens to Export: {TOKEN_JSON}
Export Formats: {REQUESTED_FORMATS}
Target Framework: {FRAMEWORK}
```

**Structured Data Request:**
```json
{
  "tokenExports": {
    "figmaJson": {
      "name": "Brand Tokens",
      "version": "1.0.0",
      "sets": {
        "Color": {
          "Primary": {
            "value": "#hexcode",
            "type": "color"
          }
        },
        "Typography": {
          "Heading/Large": {
            "value": {
              "fontFamily": "string",
              "fontSize": "number",
              "fontWeight": "number"
            },
            "type": "typography"
          }
        }
      }
    },
    "cssVariables": {
      "formatString": "css",
      "content": "string"
    },
    "scssVariables": {
      "formatString": "scss",
      "content": "string"
    },
    "tailwindConfig": {
      "formatString": "javascript",
      "content": "string"
    },
    "javascriptObject": {
      "formatString": "javascript",
      "content": "string"
    }
  }
}
```

---

#### Prompt 3: Brand Guidelines Documentation
```
System Role: You are a brand strategy expert creating comprehensive brand guidelines.

Task: Generate detailed brand guidelines covering:
1. Brand story and mission
2. Logo usage (minimum size, clear space, variations)
3. Color palette (primary, secondary, do's and don'ts)
4. Typography guidelines (font families, hierarchies, usage)
5. Photography style (tone, composition, filters)
6. Voice and tone guidelines
7. Icon system documentation
8. Component usage (buttons, cards, forms)
9. Accessibility requirements (contrast, focus states)
10. Common mistakes to avoid
11. Templates for common use cases
12. Contact info for brand questions

Format as Markdown for website rendering.

Brand Details: {BRAND_DETAILS}
```

**Structured Data Request:**
```json
{
  "brandGuidelinesDoc": {
    "sections": [
      {
        "sectionId": "uuid",
        "title": "string",
        "content": "markdown",
        "assets": [
          {
            "type": "image|video|figma_embed",
            "url": "string",
            "caption": "string"
          }
        ],
        "examples": [
          {
            "title": "string",
            "image": "url",
            "description": "string"
          }
        ],
        "dosDonts": [
          {
            "category": "string",
            "do": "string (with image)",
            "dont": "string (with image)"
          }
        ]
      }
    ]
  }
}
```

---

#### Prompt 4: Component Library Documentation
```
System Role: You are a component documentation specialist.

Task: Generate documentation for UI components including:
1. Component name and purpose
2. Anatomy (parts and subcomponents)
3. States (default, hover, active, disabled, loading)
4. Props/variants documentation
5. Usage examples (code snippets)
6. Accessibility notes (keyboard, screen reader, ARIA)
7. Common patterns and use cases
8. Related components
9. Code snippets (React, Vue, HTML)
10. Figma link to design file

Components: {COMPONENT_LIST}
Tech Stack: {TECH_STACK}
```

**Structured Data Request:**
```json
{
  "componentLibrary": {
    "components": [
      {
        "componentId": "uuid",
        "name": "string",
        "category": "form|navigation|feedback|layout|etc",
        "description": "string",
        "anatomy": {
          "parts": [
            {
              "name": "string",
              "required": "boolean",
              "description": "string"
            }
          ]
        },
        "states": [
          {
            "state": "default|hover|active|disabled|loading|error",
            "image": "url",
            "description": "string"
          }
        ],
        "props": [
          {
            "propName": "string",
            "type": "string",
            "required": "boolean",
            "defaultValue": "string",
            "description": "string"
          }
        ],
        "examples": [
          {
            "title": "string",
            "code": "string (code snippet)",
            "language": "react|html|vue"
          }
        ],
        "accessibility": {
          "keyboardSupport": "string",
          "screenReaderNotes": "string",
          "ariaAttributes": ["string"]
        }
      }
    ]
  }
}
```

---

### Admin Customization Panel
```markdown
**Brand Guidelines Website - Admin Settings**
- Brand colors (HEX/RGB input with live preview)
- Logo upload (auto-resizes and generates variations)
- Typography selection (web-safe fonts)
- Brand story and mission (rich text editor)
- Component library visibility (public/private sections)
- Figma file link
- Slack workspace integration (for brand questions)
- Analytics dashboard (guidelines page views)
- Version history (track changes to brand)
- Export formats (which to make available)
```

---

## 5. INVENTORY MANAGEMENT APP

### Purpose
Multi-channel inventory management connecting to eBay, Facebook Marketplace, Poshmark, Etsy, Depop. Track stock levels, sales, shipping, and costs.

#### Prompt 1: Inventory Management Schema
```
System Role: You are designing a multi-channel inventory management system.

Task: Create a comprehensive inventory schema supporting:
1. Product records (SKU, name, description, cost, pricing)
2. Stock levels across multiple channels
3. Channel-specific listings (SKU mapping to eBay ID, Etsy ID, etc.)
4. Sales transaction logging
5. Shipping tracking and fulfillment
6. Cost tracking (product cost, shipping cost, platform fees)
7. Profit calculations (per product, per channel)
8. Inventory alerts (low stock, overstock)
9. Barcode/QR code support
10. Supplier information and reorder points

Design for real-time sync with multiple platforms.

Primary Channels: {CHANNELS_USED}
Average Daily Sales: {SALES_VOLUME}
Product Types: {PRODUCT_CATEGORIES}
```

**Structured Data Request:**
```json
{
  "inventorySchema": {
    "product": {
      "productId": "uuid",
      "sku": "string (unique)",
      "barcode": "string",
      "name": "string (required)",
      "description": "text",
      "category": "string",
      "subcategory": "string",
      "costPrice": "number",
      "weight": "number (oz/lbs)",
      "dimensions": {
        "length": "number",
        "width": "number",
        "height": "number",
        "unit": "inches|cm"
      },
      "images": [
        {
          "url": "url",
          "primary": "boolean",
          "caption": "string"
        }
      ],
      "supplier": {
        "supplierId": "uuid",
        "name": "string",
        "reorderPoint": "number",
        "leadTime": "number (days)"
      },
      "currentStock": "number",
      "stockByLocation": {
        "warehouse": "number",
        "store": "number"
      },
      "createdDate": "ISO8601",
      "updatedDate": "ISO8601"
    },
    "channelListing": {
      "listingId": "uuid",
      "productId": "uuid (foreign key)",
      "channel": "ebay|etsy|facebook|poshmark|depop",
      "channelProductId": "string",
      "channelSKU": "string",
      "title": "string",
      "description": "text",
      "listingPrice": "number",
      "quantity": "number",
      "active": "boolean",
      "lastSyncTime": "ISO8601",
      "channelMetadata": {
        "ebay": {
          "itemId": "string",
          "category": "string",
          "conditionId": "string"
        },
        "etsy": {
          "listingId": "string",
          "quantity": "number"
        }
      }
    },
    "sale": {
      "saleId": "uuid",
      "productId": "uuid",
      "channelListing": "uuid",
      "quantity": "number",
      "salePrice": "number",
      "channel": "string",
      "buyer": {
        "name": "string",
        "email": "string",
        "address": "string"
      },
      "orderId": "string (channel-specific)",
      "status": "pending|processing|shipped|delivered|cancelled",
      "saleDate": "ISO8601",
      "shippingInfo": {
        "method": "standard|priority|express",
        "carrier": "usps|ups|fedex",
        "trackingNumber": "string",
        "shipDate": "ISO8601",
        "estimatedDelivery": "ISO8601",
        "actualDelivery": "ISO8601"
      },
      "costs": {
        "productCost": "number",
        "platformFee": "number",
        "shippingCost": "number",
        "totalCost": "number"
      },
      "profitMargin": "number (percentage)"
    }
  }
}
```

---

#### Prompt 2: Multi-Channel Sync & Integration Manager
```
System Role: You are an integration specialist designing multi-platform inventory sync.

Task: Create integration logic for:
1. Real-time stock level sync across channels
2. Automatic out-of-stock delisting
3. Price synchronization (with channel-specific markups)
4. Order import from each platform (eBay, Etsy, Facebook, Poshmark, Depop)
5. Shipping label generation
6. Error handling and sync conflicts
7. Manual override capability
8. Sync history and audit trail
9. Webhook listeners for platform events
10. Reconciliation reports (expected vs actual inventory)

Include error scenarios and recovery processes.

Channels to Integrate: {CHANNELS}
Sync Frequency: {SYNC_INTERVAL}
Inventory Source: {PRIMARY_SOURCE}
```

**Structured Data Request:**
```json
{
  "multiChannelSync": {
    "syncConfig": {
      "syncFrequency": "real-time|5min|15min|hourly",
      "primaryInventorySource": "local_db|ebay|etsy",
      "conflictResolution": "primary_source_wins|manual_review|last_update_wins"
    },
    "channelIntegrations": [
      {
        "channel": "ebay|etsy|facebook|poshmark|depop",
        "config": {
          "apiKey": "encrypted",
          "webhookUrl": "url",
          "supportedActions": [
            "list_product",
            "update_inventory",
            "update_price",
            "create_shipping_label"
          ]
        },
        "mapping": {
          "localSKU": "channelSKU",
          "localPrice": "channelPrice",
          "localQuantity": "channelQuantity"
        }
      }
    ],
    "syncRules": [
      {
        "ruleId": "uuid",
        "name": "Auto-delist when out of stock",
        "trigger": "inventory = 0",
        "action": "delist_all_channels",
        "excludeChannels": ["facebook"]
      }
    ],
    "syncHistory": [
      {
        "syncId": "uuid",
        "timestamp": "ISO8601",
        "channel": "string",
        "itemsSynced": "number",
        "errors": "number",
        "details": "string"
      }
    ]
  }
}
```

---

#### Prompt 3: Sales & Profit Analytics
```
System Role: You are a business analytics expert.

Task: Generate real-time analytics dashboards showing:
1. Sales by channel (revenue, units, trends)
2. Profit margins by product/channel
3. Best selling products (top 10)
4. Inventory turnover rate
5. Average order value
6. Shipping cost analysis
7. Platform fee impact
8. Customer repeat rate
9. Inventory health (overstocked vs low stock)
10. Forecasting (predict demand for next 30 days)

Include time period filters and export capability.

Data Scope: {TIME_PERIOD}
Granularity: {DAILY|WEEKLY|MONTHLY}
Channels to Report: {CHANNELS}
```

**Structured Data Request:**
```json
{
  "analyticsMetrics": {
    "dashboardId": "uuid",
    "timeRange": {
      "startDate": "ISO8601",
      "endDate": "ISO8601"
    },
    "metrics": {
      "totalRevenue": "number",
      "totalUnits": "number",
      "averageOrderValue": "number",
      "profitMargin": "number (percentage)"
    },
    "byChannel": [
      {
        "channel": "string",
        "revenue": "number",
        "units": "number",
        "profit": "number",
        "fees": "number",
        "trends": {
          "revenueChange": "number (percentage)",
          "unitChange": "number (percentage)"
        }
      }
    ],
    "topProducts": [
      {
        "productId": "uuid",
        "name": "string",
        "unitsSold": "number",
        "revenue": "number",
        "profitMargin": "number"
      }
    ],
    "shippingAnalysis": {
      "averageShippingCost": "number",
      "shippingAsPercentageOfSale": "number",
      "costByCarrier": [
        {
          "carrier": "string",
          "averageCost": "number",
          "volume": "number"
        }
      ]
    }
  }
}
```

---

#### Prompt 4: Shipping & Fulfillment Automation
```
System Role: You are a logistics specialist.

Task: Create shipping automation including:
1. Shipping label generation (USPS, UPS, FedEx)
2. Carrier selection optimization (cost vs speed)
3. Multi-item order consolidation
4. International shipping rules
5. Shipping notification to buyers
6. Tracking number update to marketplace
7. Return label generation
8. Batch printing capability
9. Packing list generation
10. Delivery confirmation logging

Include rate shopping and carrier selection rules.

Preferred Carriers: {CARRIERS}
Volume Discount Available: {YES|NO}
International Shipping: {YES|NO}
```

**Structured Data Request:**
```json
{
  "shippingAutomation": {
    "shippingLabel": {
      "labelId": "uuid",
      "orderId": "uuid",
      "products": [
        {
          "productId": "uuid",
          "quantity": "number"
        }
      ],
      "shippingAddress": {
        "name": "string",
        "street": "string",
        "city": "string",
        "state": "string",
        "zip": "string",
        "country": "string"
      },
      "carrier": "usps|ups|fedex",
      "serviceLevel": "standard|priority|express",
      "weight": "number",
      "estimatedCost": "number",
      "trackingNumber": "string",
      "labelUrl": "url",
      "printedDate": "ISO8601",
      "status": "created|printed|shipped|delivered"
    },
    "carrierConfig": [
      {
        "carrier": "usps|ups|fedex",
        "apiKey": "encrypted",
        "accountNumber": "string",
        "rates": {
          "standard": "number",
          "priority": "number",
          "express": "number"
        },
        "pickupSchedule": "daily|mon_wed_fri"
      }
    ],
    "shippingRules": [
      {
        "ruleId": "uuid",
        "name": "Standard domestic shipping",
        "conditions": {
          "weight": "< 1 lb",
          "destination": "domestic"
        },
        "action": {
          "carrier": "usps",
          "serviceLevel": "standard",
          "estimatedDays": 5-7
        }
      }
    ]
  }
}
```

---

### Admin Customization Panel
```markdown
**Inventory App - Admin Settings**
- Channel connections (OAuth setup for each platform)
- Pricing strategy (base price + channel-specific markups)
- Inventory sync frequency (real-time vs scheduled)
- Shipping carrier preferences and rates
- Tax rate by location (if applicable)
- Stock alert thresholds (low stock, overstock)
- Barcode format (Code128, QR, etc.)
- Default packing materials and weights
- Return policy settings
- Currency and timezone
```

---

## 6. BOOK WRITING APP

### Purpose
Collaborative book writing platform with versioning, chapter management, terminology dictionary, formatting templates, and submission-ready export options.

#### Prompt 1: Book Manuscript Management Schema
```
System Role: You are designing a comprehensive book writing and management system.

Task: Create data structures for:
1. Book projects (title, author, genre, target audience)
2. Chapter organization and sequencing
3. Version control (full manuscript versions with change tracking)
4. Word count and reading time tracking
5. Chapter-level notes and outlines
6. Scene/section breakdown (for chapters)
7. Timeline and deadline tracking
8. Collaborator roles and permissions
9. Revision history (track all changes)
10. Export formats (DOCX, PDF, ePub, manuscript format)

Include creative writing metadata (POV, tone, style notes).

Book Genre: {GENRE}
Target Word Count: {WORD_COUNT}
Collaborators: {NUMBER_OF_COLLABORATORS}
Publishing Timeline: {TIMELINE}
```

**Structured Data Request:**
```json
{
  "bookManuscriptSchema": {
    "book": {
      "bookId": "uuid",
      "title": "string",
      "author": "userId",
      "collaborators": [
        {
          "userId": "uuid",
          "role": "co-author|editor|beta-reader|publisher",
          "permissions": ["read", "write", "comment", "approve"]
        }
      ],
      "genre": "fiction|non-fiction|mystery|romance|science_fiction|etc",
      "targetAudience": "string",
      "synopsis": "text",
      "targetWordCount": "number",
      "currentWordCount": "number",
      "estimatedCompletionDate": "ISO8601",
      "status": "planning|drafting|editing|publishing|published",
      "coverImage": {
        "url": "url",
        "designer": "string"
      },
      "createdDate": "ISO8601",
      "updatedDate": "ISO8601"
    },
    "chapter": {
      "chapterId": "uuid",
      "bookId": "uuid",
      "chapterNumber": "number",
      "title": "string",
      "content": "markdown",
      "wordCount": "number",
      "readingTime": "number (minutes)",
      "outline": "markdown (detailed chapter outline)",
      "notes": "text (writing notes, ideas)",
      "pov": "first_person|second_person|third_person_limited|third_person_omniscient",
      "tone": "string (descriptive for editor/AI reference)",
      "status": "draft|in_review|revision|final",
      "scenes": [
        {
          "sceneId": "uuid",
          "title": "string",
          "order": "number",
          "location": "string",
          "characters": ["string"],
          "summary": "string"
        }
      ],
      "versionHistory": [
        {
          "versionNumber": "number",
          "timestamp": "ISO8601",
          "author": "userId",
          "changes": "string",
          "wordCount": "number",
          "content": "markdown"
        }
      ],
      "comments": [
        {
          "commentId": "uuid",
          "author": "userId",
          "text": "string",
          "timestamp": "ISO8601",
          "resolved": "boolean",
          "suggestion": "string (optional)"
        }
      ],
      "createdDate": "ISO8601",
      "lastEditedDate": "ISO8601"
    },
    "terminologyEntry": {
      "entryId": "uuid",
      "bookId": "uuid",
      "term": "string",
      "definition": "text",
      "category": "character|location|concept|magic_system|world_building|plot|other",
      "firstAppearance": "chapterId",
      "aliases": ["string"],
      "details": {
        "character": {
          "fullName": "string",
          "age": "string",
          "role": "protagonist|antagonist|supporting|etc",
          "arc": "string"
        },
        "location": {
          "geography": "string",
          "significance": "string"
        },
        "concept": {
          "explanation": "text",
          "relevance": "string"
        }
      }
    }
  }
}
```

---

#### Prompt 2: Intelligent Writing Assistant
```
System Role: You are an AI writing coach and editor specializing in book development.

Task: Provide assistance for:
1. Character development questionnaires
2. Plot hole detection (story consistency)
3. Pacing analysis (chapter-by-chapter)
4. Dialogue quality assessment
5. Description balance (show vs tell)
6. Tone consistency across chapters
7. World-building coherence
8. Theme reinforcement suggestions
9. Reader engagement predictions
10. Structural recommendations

Analyze manuscript and provide actionable feedback.

Manuscript: {CHAPTER_CONTENT}
Genre: {GENRE}
Target Audience: {AUDIENCE}
Current Issues: {KNOWN_ISSUES}
```

**Structured Data Request:**
```json
{
  "writingAssistance": {
    "analysisId": "uuid",
    "chapterId": "uuid",
    "analysisType": "character|plot|pacing|dialogue|description|tone|worldbuilding|themes|engagement|structure",
    "findings": [
      {
        "findingId": "uuid",
        "category": "string",
        "issue": "string",
        "severity": "critical|high|medium|low",
        "location": "page or paragraph reference",
        "suggestion": "string",
        "example": "string",
        "relatedFindings": ["findingId"]
      }
    ],
    "overallFeedback": "string",
    "strengths": ["string"],
    "areasForImprovement": ["string"],
    "actionItems": [
      {
        "priority": 1-10,
        "item": "string",
        "timeEstimate": "string"
      }
    ],
    "readabilityMetrics": {
      "flesch_kincaid_grade": "number",
      "averageSentenceLength": "number",
      "varietyScore": 0-100,
      "engagementScore": 0-100
    }
  }
}
```

---

#### Prompt 3: Formatting & Submission Template
```
System Role: You are a book formatting and submission specialist.

Task: Create formatting templates for:
1. Manuscript submission format (industry standard)
   - Header (author, word count, genre)
   - Page formatting (single-spaced, specific margins)
   - Chapter breaks and formatting
   - Scene breaks (***, #, ---)
2. Trademark office submission
   - Copyright page format
   - ISBN placeholder
   - Legal text requirements
3. Publishing house submission
   - Cover page format
   - Author bio page
   - Table of contents
4. Self-publishing formats
   - Print-ready PDF
   - ePub for distribution
   - KDP formatting (Amazon)
5. Chapter template standardization

Include downloadable templates and style guides.

Target Submission: {SUBMISSION_TYPE}
Publishing Path: {TRADITIONAL|SELF_PUBLISH}
```

**Structured Data Request:**
```json
{
  "formattingTemplates": {
    "manuscriptSubmission": {
      "docType": "manuscript_submission",
      "fileFormat": "docx|pdf",
      "pageSetup": {
        "margins": "1 inch",
        "lineSpacing": "single|double",
        "font": "times_new_roman|courier",
        "fontSize": 12,
        "pageNumbers": "header|footer"
      },
      "headerFormat": {
        "line1": "Author Name / Book Title / Genre",
        "line2": "Word Count: {number}",
        "line3": "ISBN: {placeholder}"
      },
      "chapterBreak": "Page Break",
      "sceneBreak": "# # #",
      "template": "markdown_with_formatting_rules"
    },
    "trademarkSubmission": {
      "docType": "trademark_submission",
      "requiredPages": [
        "cover_page",
        "copyright_page",
        "table_of_contents",
        "main_content"
      ],
      "legalText": {
        "copyrightNotice": "© [Year] [Author Name]. All rights reserved.",
        "disclaimer": "string",
        "publisherInfo": "string"
      }
    },
    "publishingFormats": {
      "ebook": {
        "format": "epub|mobi|pdf",
        "specifications": "object"
      },
      "print": {
        "format": "pdf",
        "dimensions": "6x9|7x10|etc",
        "specifications": "object"
      }
    }
  }
}
```

---

#### Prompt 4: Collaborative Editing & Comments
```
System Role: You are designing a collaborative editing workflow for book teams.

Task: Create systems for:
1. Comment threads (suggestions, questions, feedback)
2. Track changes (showing edits from all collaborators)
3. Comment resolution workflow
4. Editing passes (developmental → line editing → proofreading)
5. Approval workflows (author → editor → publisher)
6. Version comparison (side-by-side view of changes)
7. Notification system (when commented on, approved, etc.)
8. Conflict resolution (when multiple editors make changes)
9. Comment tagging (character note, plot hole, typo, etc.)
10. Export with/without track changes

Include permissions and role-based access.

Collaborators: {TEAM_MEMBERS}
Editorial Process: {PROCESS_STEPS}
Approval Required: {APPROVAL_PATH}
```

**Structured Data Request:**
```json
{
  "collaborativeEditing": {
    "comment": {
      "commentId": "uuid",
      "chapterId": "uuid",
      "author": "userId",
      "type": "comment|suggestion|question|approval|rejection",
      "tag": "character|plot|pacing|dialogue|grammar|style|continuity|research|other",
      "text": "string",
      "attachedText": "quoted text from manuscript",
      "position": {
        "paragraph": "number",
        "offset": "number"
      },
      "timestamp": "ISO8601",
      "resolved": "boolean",
      "resolution": "accepted|rejected|acknowledged|string",
      "replies": [
        {
          "replyId": "uuid",
          "author": "userId",
          "text": "string",
          "timestamp": "ISO8601"
        }
      ]
    },
    "editingPass": {
      "passId": "uuid",
      "bookId": "uuid",
      "passType": "developmental|line|copy|proofreading",
      "editor": "userId",
      "startDate": "ISO8601",
      "dueDate": "ISO8601",
      "completedDate": "ISO8601|null",
      "status": "not_started|in_progress|completed|approved",
      "commentsCreated": "number",
      "commentsResolved": "number"
    },
    "approvalWorkflow": {
      "workflowId": "uuid",
      "bookId": "uuid",
      "steps": [
        {
          "stepNumber": "number",
          "role": "author|editor|publisher",
          "action": "approve|request_changes|reject",
          "dueDate": "ISO8601",
          "completed": "boolean",
          "completedDate": "ISO8601|null",
          "notes": "string"
        }
      ]
    }
  }
}
```

---

### Admin Customization Panel
```markdown
**Book Writing App - Admin Settings**
- Genre categories (add/edit)
- Collaborator roles and permissions
- Editing pass types (customize workflow)
- Terminology categories (character, location, concept, etc.)
- Export formats (enable/disable)
- Submission templates (customize for submission type)
- Notification preferences (email on comment, approval, etc.)
- Version retention policy (how many versions to keep)
- Backup frequency and location
- Writing goal tracker (daily/weekly targets)
```

---

## 7. BACKEND PLATFORM GUIDE

### Low-Cost Backend Options for MVP & Growth

#### Database Options

| Platform | Best For | Free Tier | Scaling | Notes |
|----------|----------|-----------|---------|-------|
| **Supabase** | PostgreSQL + Auth + Real-time | 500MB, 2GB bandwidth/mo | Pay-per-use ($0.0125 per GB) | Open-source Firebase alternative, great DX, real-time subscriptions |
| **Firebase** | Real-time + quick setup | 1GB storage, 100 connections | Pay-per-use ($6/100k ops) | Google-backed, easy auth, serverless |
| **MongoDB Atlas** | Document-based flexibility | 512MB, 3 shared clusters | Pay-per-GB ($0.10-0.35) | Great for rapid iteration, flexible schema |
| **PlanetScale** | MySQL serverless | 5GB storage, unlimited connections | Pay-per-usage ($95+ month when scaling) | MySQL compatibility, excellent for Django/Rails/Node |
| **Turso** | SQLite + Edge | 9GB free, unlimited databases | Pay-per-usage | Newly emerged, lightweight, edge-ready |

**Recommendation**: Start with **Supabase** (PostgreSQL + Auth + Real-time) or **Firebase** (fastest setup). Move to PlanetScale when you exceed free tier.

---

#### Storage Options

| Platform | Best For | Free Tier | Cost | Notes |
|----------|----------|-----------|------|-------|
| **Supabase Storage** | Files, images, documents | 1GB | $0.075/GB | Integrated with Supabase |
| **Cloudinary** | Image optimization | 10GB/month | $99+ | Auto compression, CDN, transformations |
| **AWS S3** | General purpose | 5GB (1 year) | $0.023/GB | Industry standard, complex pricing |
| **Google Cloud Storage** | Google ecosystem | 5GB (1 year) | $0.020/GB | Integrates with Firebase |
| **Backblaze B2** | Cold storage | 10GB free | $0.006/GB | Cheapest option for backups |

**Recommendation**: Start with **Supabase Storage** for app files. Use **Backblaze B2** for backups and archives (very cheap).

---

#### Authentication Options

| Platform | Best For | Free Tier | Cost | Notes |
|----------|----------|-----------|------|-------|
| **Supabase Auth** | Built-in, with DB | Unlimited | Free with Supabase | PostgreSQL JWT, OAuth built-in |
| **Firebase Auth** | Social + email | Unlimited | Free with Firebase | Google, Facebook, Apple, email/password |
| **Auth0** | Enterprise-grade | Unlimited users | $99+/month | Industry standard, many integrations |
| **Clerk** | Modern DX | 10k monthly active users | Free tier, then $99+ | Excellent developer experience, fast setup |

**Recommendation**: Use **Supabase Auth** (PostgreSQL users) or **Firebase Auth** (serverless users).

---

#### Backend/Compute Options

| Platform | Best For | Free Tier | Cost | Notes |
|----------|----------|-----------|------|-------|
| **Vercel** | Next.js + Functions | 100GB bandwidth/month | $20-150 | Easiest Node.js deployment |
| **Netlify** | Static + Functions | 125k functions/month | $11-500 | Great for jamstack + serverless |
| **Render** | General compute | 100 hours/month free | $7-580 | All languages, easy deployment |
| **Railway** | Infrastructure focus | $5 free credit/month | $7+ | Pay-per-usage, Docker-friendly |
| **AWS Lambda** | Serverless scale | 1M requests free | $0.0000002/request | Most flexible, complex pricing |
| **Google Cloud Run** | Container scale | 2M requests/month | $0.00001667/request | Container-based, fast cold starts |

**Recommendation**: Use **Vercel** or **Netlify** for Node.js. **Render** for Python/other languages.

---

#### Email Service Options

| Platform | Best For | Free Tier | Cost | Notes |
|----------|----------|-----------|------|-------|
| **SendGrid** | Transactional email | 100/day | $9.95-300/month | Industry standard, SMTP, API |
| **Mailgun** | Email + webhooks | 1000/month | $15+ | Great for automation, webhook events |
| **Resend** | React email templates | 100/day (free tier) | $20/month | Built for modern stacks, easy templates |
| **AWS SES** | Cost-effective | 62k emails/month (1st year) | $0.0001/email | Cheapest at scale, steeper learning curve |
| **Brevo** | Marketing + transactional | 300/day | $20-1400/month | Combined platform, good for SMB |

**Recommendation**: Start with **Resend** (modern DX) or **SendGrid** (industry standard). Scale to **AWS SES**.

---

#### Media/File Processing

| Platform | Best For | Free Tier | Cost | Notes |
|----------|----------|-----------|------|-------|
| **Mux** | Video streaming | 1k free hours | $0.0035/hour | Video hosting, adaptive streaming |
| **Cloudinary** | Image processing | 10GB/month | $99+ | Auto compression, transformations, CDN |
| **Imaginary** | Image resizing | Self-hosted | Free (open-source) | Lightweight, Docker-ready |

**Recommendation**: Use **Cloudinary** for production image optimization. Self-host **Imaginary** for cost-sensitive operations.

---

#### Analytics & Monitoring

| Platform | Best For | Free Tier | Cost | Notes |
|----------|-----------|-----------|------|-------|
| **Vercel Analytics** | Web vitals | 2500 events/day | $10+ | Built into Vercel |
| **Google Analytics 4** | Traffic analysis | Unlimited | Free | Standard web analytics |
| **PostHog** | Product analytics | 1M events/month free | $450+ | Privacy-friendly, self-hostable |
| **Sentry** | Error tracking | 5k events/month | $29+ | Indispensable for debugging |

**Recommendation**: Use **Google Analytics 4** (free) + **Sentry** (free tier).

---

#### Recommended Free Tier Stack for MVP

```
Database: Supabase (500MB PostgreSQL + Auth)
Storage: Supabase Storage (1GB) + Backblaze B2 (backups)
Backend: Vercel (Next.js) or Render (other frameworks)
Email: SendGrid (100/day) or Resend (100/day)
Analytics: Google Analytics 4 (free) + Sentry (free)
CDN: Vercel/Netlify built-in or Cloudflare (free)

Estimated Monthly Cost at MVP Scale: $0 (all free tiers)
```

---

#### Scaling Progression

**Phase 1: MVP (Free)**
- Supabase (500MB)
- Vercel/Netlify Functions
- SendGrid free tier
- Google Analytics 4

**Phase 2: Early Growth ($50-100/month)**
- Supabase paid ($25/month)
- Vercel Pro ($20/month) or Render ($7/month)
- SendGrid plan ($20-30/month)
- Additional storage as needed

**Phase 3: Established Product ($200-500/month)**
- PlanetScale paid tier ($95/month) or Supabase higher tier
- Dedicated compute (Vercel Pro $150+ or AWS)
- Dedicated email service
- CDN upgrade (Cloudflare, CloudFront)
- Monitoring and logging tools

---

#### Integration Recommendations

**For Node.js/Next.js Apps**:
```
Frontend: React/Next.js
Backend: Vercel Functions (Node.js)
Database: Supabase (PostgreSQL)
Auth: Supabase Auth
Storage: Supabase Storage
Email: SendGrid / Resend
Monitoring: Sentry + Google Analytics
```

**For Python Apps**:
```
Backend: Render or Railway (Flask/Django)
Database: MongoDB Atlas or Supabase
Storage: AWS S3 or Google Cloud Storage
Auth: Firebase Auth or custom with JWT
Email: SendGrid
Monitoring: Sentry
```

**For Multi-Language Microservices**:
```
Orchestration: Docker + Railway or Render
Database: Supabase (shared) + MongoDB (documents)
Storage: Backblaze B2 (cost-effective)
Message Queue: Redis (Upstash free tier)
Email: SendGrid
Monitoring: Sentry + custom logging
```

---

### Cost Estimation Templates

**Leads Database (1000 leads)**:
- Supabase: $0 (under free tier)
- Storage: $0
- Compute: $0 (Vercel free)
- Email: $0 (SendGrid free tier)
- **Total: $0/month**

**CMS Platform (50 posts/month)**:
- Supabase: $0-5
- Storage: $0 (1GB free for images)
- Compute: $0-20 (Vercel)
- Email: $0-10 (SendGrid)
- **Total: $0-35/month**

**Inventory App (100 SKUs, 50 sales/day)**:
- Supabase: $5-10
- Storage: $0-5
- Compute: $20-50 (Vercel/Render)
- Email: $10-20 (SendGrid)
- **Total: $35-85/month**

---

## 8. DEVELOPER TERMS GLOSSARY

### A

**AJAX** - Asynchronous JavaScript and XML; technique for making background HTTP requests without reloading page

**Animation** - Smooth transition between states; CSS animations (keyframes) or JavaScript-driven motion

**API** - Application Programming Interface; set of rules for software to communicate

**Async** - Asynchronous; code runs without blocking other operations; uses callbacks, promises, or async/await

**Attribute** - HTML property modifying an element; example: `<input type="text" placeholder="Name">`

**Auth/Authentication** - Verifying user identity; username/password, OAuth, JWT tokens

---

### B

**Backbone** - Data structure or framework supporting primary functionality

**Backend** - Server-side logic, databases, and APIs; opposite of frontend

**Badge** - Small UI element displaying count or status; often circular

**Batch Processing** - Processing multiple items at once rather than individually

**Blob** - Binary Large Object; data format for images, videos, binary files

**Boolean** - Data type with two values: true or false

**Bounce Rate** - Percentage of users leaving site without interacting

**Box Model** - CSS concept; content, padding, border, margin (outer to inner)

**Breakpoint** - Device width threshold where responsive design adapts; typically 640px, 768px, 1024px, 1280px

**Button** - Interactive UI element triggering action on click

---

### C

**Cache** - Temporary storage for fast retrieval; browser cache, Redis cache, CDN cache

**Callback** - Function passed to another function, executed after event or operation

**CMS** - Content Management System; platform for creating, editing, publishing content

**Carousel** - UI component cycling through multiple items; image slider

**CDN** - Content Delivery Network; distributed servers delivering static content quickly

**CRUD** - Create, Read, Update, Delete; four basic data operations

**CSS** - Cascading Style Sheets; language for styling HTML

**Cursor** - Mouse pointer; CSS `cursor` property changes appearance

**Custom Hook** - React function reusing component logic; naming convention: `useSomething()`

---

### D

**Dark Mode** - Low-light theme using dark backgrounds and light text; opposite of light mode

**Data Binding** - Linking data to UI so changes sync automatically

**Debounce** - Delaying function execution until user stops triggering; used in search inputs

**Default Value** - Initial value for form input or variable

**Dependency** - External library or module required by code

**Deploy** - Making application live on production server

**DOM** - Document Object Model; tree structure representing HTML in browser memory

**Dynamic Content** - Content changing based on user interaction or data; opposite of static

---

### E

**Elevation** - Depth perception in UI created by shadows; higher elevation = more prominent

**Endpoint** - Specific URL on API responding to requests; `/api/users` is an endpoint

**ESLint** - JavaScript linter; catches code errors and enforces style

**Event** - User action triggering code; click, hover, scroll, form submission

**Event Listener** - Code responding to specific event; `element.addEventListener('click', handler)`

**Execution Context** - Scope in which code runs; determines variable availability

---

### F

**Fallback** - Backup option if primary fails; CSS fallback colors, font fallbacks

**Fetch** - Browser API for making HTTP requests; modern replacement for XMLHttpRequest

**Flexbox** - CSS layout model using `display: flex`; flexible, responsive containers

**Float** - Legacy CSS layout technique; modern code prefers flexbox/grid

**Focus** - When element receives keyboard attention; important for accessibility

**Focus Trap** - Keyboard navigation confined within modal or component

**Font Weight** - Thickness of text; values: 100 (thin) to 900 (black)

**Form** - HTML element grouping inputs; collects user data

**Frontend** - Client-side code; browser, HTML, CSS, JavaScript

---

### G

**Game App Terminology** (Leaderboard, Achievements, etc.)

**Achievement** - Award given to player for reaching goal; unlockable milestone

**Leaderboard** - Ranked list of top players/scores; global or friend-based

**XP/Experience Points** - Currency for progression; earn by completing actions

**Skill Tree** - Menu system showing learnable abilities; player chooses path

**Boss** - Difficult enemy requiring specific strategy; final challenge in level

**Loot** - Items dropped by defeated enemies; treasure or rewards

**Spawn** - Location where character or enemy appears; respawn = reappear

**Cooldown** - Time delay before ability can be used again

---

### G (continued - General)

**Grid** - CSS layout model using `display: grid`; powerful for complex layouts

**GUID/UUID** - Globally Unique Identifier; random ID ensuring uniqueness across systems

---

### H

**Hash** - Cryptographic function generating fixed-length string from input; one-way operation

**Hover** - CSS state when mouse over element; `:hover` pseudo-class

**HTML** - HyperText Markup Language; markup language structuring web pages

**HTTP** - HyperText Transfer Protocol; protocol for web communication

**HTTPS** - HTTP Secure; encrypted version of HTTP using SSL/TLS

---

### I

**Icon** - Small graphic symbol representing concept or action

**Input** - Form field accepting user text; `<input type="text">`

**Instance** - Specific object created from class or template

**Interpolation** - Calculating intermediate values; used in animations and gradients

**IOC** - Inversion of Control; framework calls your code; dependency injection

---

### J

**JavaScript** - Programming language running in browsers; ES6+ modern syntax

**JWT** - JSON Web Token; secure token containing user info; stateless authentication

**JSON** - JavaScript Object Notation; lightweight data format; human-readable

---

### K

**Kebab Case** - Naming convention: `my-component-name`; dashes between words

**Keyframe** - Point in animation defining state at specific time; `@keyframes` CSS rule

**Keyword** - Reserved word in programming language; can't use as variable name

---

### L

**Lazy Loading** - Deferring resource loading until needed; improves performance

**Leaderboard** - See Game App Terminology

**Lexical Scope** - Variable accessible within defined scope; function scope

**Line Height** - Vertical spacing between text lines; controls readability

**localStorage** - Browser API storing data persistently; accessible across sessions

**Loop** - Code repetition; `for`, `while`, `forEach`, `map`

---

### M

**Margin** - Outer spacing around element; pushes away from neighbors

**Markup** - HTML tags structuring content

**Media Query** - CSS rule applying styles based on conditions; `@media (max-width: 768px)`

**Memo/Memoization** - Caching function results; `React.memo`, `useMemo`

**Method** - Function belonging to object or class

**Middleware** - Software layer processing requests/responses; Express.js example

**Modal** - Dialog box overlaying main content; requires user interaction before closing

**Module** - Reusable code file; exported functions/classes

**Mount** - When React component rendered and added to DOM; opposite is unmount

**Mutation** - Changing data in place; `array.push()` mutates; spread operator `[...array]` doesn't

---

### N

**Namespace** - Container for related identifiers; prevents naming conflicts

**Null** - Value representing no value; intentional absence

**Number** - Numeric data type; integer or floating-point

---

### O

**Object** - Data structure with key-value pairs; `{ name: "John", age: 30 }`

**Opacity** - Transparency level; 0 (invisible) to 1 (opaque)

**Optimization** - Improving performance; code splitting, lazy loading, caching

**Outline** - Border around element for focus visibility; important for keyboard navigation

**Overflow** - How element handles content exceeding boundaries; `hidden`, `scroll`, `auto`

---

### P

**Padding** - Inner spacing inside element; pushes content away from borders

**Palette** - Set of colors used in design; color scheme

**Param/Parameter** - Variable in function definition; receives argument when called

**Parse** - Converting text into usable data structure; `JSON.parse()`, `parseInt()`

**Performance** - Speed and efficiency; Lighthouse score, Core Web Vitals

**Persist** - Saving data permanently; database, localStorage, file system

**Placeholder** - Hint text in form input; `<input placeholder="Email">`

**Promise** - JavaScript object representing async operation; states: pending, fulfilled, rejected

**Prop/Property** - Attribute passed to component; React `props`, CSS `properties`

**Prototype** - Original object used as template; JavaScript prototypal inheritance

**Pseudo-class** - CSS selector for element state; `:hover`, `:focus`, `:active`

**Pseudo-element** - CSS creating virtual element; `::before`, `::after`

---

### Q

**Query** - Search/request for data; SQL query, GraphQL query, HTTP query params

**Queue** - Data structure; first-in-first-out (FIFO); tasks processed in order

---

### R

**Reactive** - UI updates automatically when data changes; Vue, React, Angular paradigm

**Refactor** - Reorganizing code without changing functionality; improves readability

**Ref** - Direct access to DOM element; React `useRef` hook

**Regular Expression/Regex** - Pattern for matching text; `/[a-z]+/`, used for validation

**Relative Unit** - Size relative to parent; `em`, `rem`, `%` vs absolute `px`

**Render** - Converting component to DOM; React render cycle

**Repository** - Git storage for code; remote (GitHub) or local

**REST** - Representational State Transfer; API design pattern; GET, POST, PUT, DELETE methods

**Return** - Function output value; `return result;`

---

### S

**Scope** - Region where variable is accessible; global, function, block scope

**Scroll** - Moving content when exceeds viewport; `overflow: scroll`

**Semantic HTML** - HTML tags with meaning; `<button>`, `<nav>`, `<header>` vs `<div>`

**Selector** - CSS pattern selecting HTML elements; class `.className`, id `#idName`, element `div`

**sessionStorage** - Browser storage lasting only current browser session; cleared on close

**Shadowing/Shadow Effect** - Adding depth perception with drop shadows; `box-shadow` in CSS

**Slice** - Copying portion of array/string without mutation; `array.slice(0, 5)`

**Smooth Scroll** - Animation scrolling to element; `scroll-behavior: smooth;`

**Sort** - Arranging items in order; `array.sort()`, ascending/descending

**Specificity** - CSS rule priority; inline styles (1000) > id (100) > class (10) > element (1)

**Splice** - Modifying array in place; removes/adds elements; mutates original

**State** - Current data of component; changes trigger re-render in React

**Storybook** - Component development environment; isolated component testing and documentation

**String** - Text data type; `"hello"` or `'world'`

**Stroke** - Outline of shape; CSS `stroke` in SVG

**SVG** - Scalable Vector Graphics; resolution-independent image format

---

### T

**Template** - Reusable structure; HTML template, code template, component template

**Throttle** - Limiting function execution frequency; prevent excessive calls during scroll

**Token** - Meaningful unit in code; JWT token for auth, design token for values

**Tooltip** - Small popup displaying when hovering over element; context help

**Transform** - Modifying element visually without affecting layout; `translate`, `rotate`, `scale`

**Transition** - Smooth change between CSS states; `transition: all 0.3s ease;`

**Type** - Category of data; string, number, boolean, array, object, null, undefined

**TypeScript** - Superset of JavaScript adding static typing; compiles to JavaScript

---

### U

**UI/User Interface** - Visual elements user interacts with; buttons, inputs, menus

**Undefined** - Variable declared but not assigned value; opposite of `null`

**URL** - Uniform Resource Locator; web address; `https://example.com/path?query=value`

**UX/User Experience** - Overall experience using product; design, usability, performance

---

### V

**Variable** - Named container storing value; `let x = 5;`

**Vendor Prefix** - Browser-specific CSS prefix; `-webkit-`, `-moz-`, `-ms-`, `-o-`

**Viewport** - Visible browser area; `<meta name="viewport" content="width=device-width">`

**Vertical Rhythm** - Consistent spacing between elements; improves visual hierarchy

**Visibility** - CSS property hiding element while maintaining layout space; `visibility: hidden`

---

### W

**Whitespace** - Empty space in layout; improves readability and focus

**Widget** - Reusable UI component; calendar widget, dropdown widget

**Width** - Horizontal dimension; CSS `width` property

---

### X

**XPath** - XML path language; selecting nodes in XML documents

---

### Y

**Yarn** - Package manager alternative to npm; `yarn add package-name`

---

### Z

**Z-Index** - Stacking order in third dimension; higher values on top; `z-index: 100`

---

## Quick Reference Indexes

### By Category

**React/JavaScript**
- State, Props, Ref, Hook, Custom Hook, Callback, Promise, Async, Debounce, Throttle, Memoization, Render, Mount, Mutation

**CSS/Styling**
- Flexbox, Grid, Box Model, Margin, Padding, Border, Opacity, Transform, Transition, Animation, Keyframe, Pseudo-class, Pseudo-element, Specificity, Vendor Prefix, Z-Index, Shadow

**Accessibility**
- Focus, Focus Trap, Outline, Keyboard Navigation, Semantic HTML, ARIA

**Performance**
- Lazy Loading, Caching, CDN, Minification, Code Splitting, Optimization, Debounce, Throttle

**Databases/Backend**
- CRUD, Query, API, Endpoint, REST, JWT, Hash, Database, Migration, Schema

**Game Development**
- Leaderboard, Achievement, XP, Skill Tree, Boss, Loot, Spawn, Cooldown

**UI/UX**
- Animation, Carousel, Badge, Button, Tooltip, Modal, Icon, Palette, Contrast, Whitespace, Vertical Rhythm, Elevation, Shadowing

---

### Emoji Quick Search

🎮 Gaming Terms: Achievement, Boss, Cooldown, Leaderboard, Loot, Skill Tree, Spawn, XP

🎨 Design/Visual: Animation, Badge, Carousel, Color, Contrast, Elevation, Icon, Opacity, Palette, Shadow, Transform, Transition, Whitespace

⚙️ Backend: API, Auth, Cache, CDN, CRUD, Database, Endpoint, Hash, JWT, Middleware, Query, REST, Schema

💻 Frontend: CSS, HTML, JavaScript, React, Selector, State, TypeScript

🔍 Search: Regex, Query, Selector, XPath

📦 Package/Module: Bundle, Dependency, Export, Import, Module, Package, Repository

🚀 Performance: Caching, Code Splitting, Lazy Loading, Minification, Optimization

---

**Last Updated**: January 2026
**Version**: 1.0
**Maintained By**: Digital Allies Development Team

