# TWiST Marketing Team Accountability Structure - Mermaid Charts

This document contains interactive Mermaid.js organizational charts for TWiST Beauty's marketing team accountability structure, roles, responsibilities, and workflow processes.

## 📊 Available Charts

### 1. Marketing Team Hierarchy & Accountability Structure
Complete organizational structure showing marketing team roles and reporting relationships.

```mermaid
graph TD
    CMO[Tina Delasi<br/>CMO<br/>Marketing Strategy & Leadership]
    
    subgraph "Core Team"
        MG[Margaret<br/>Marketing & Customer Growth<br/>Campaign Execution & Engagement]
        DM[Ayoola<br/>Digital Marketing Content Specialist<br/>Blog Writing & Storytelling]
        SM[Betty<br/>Social Media Management Intern<br/>Scheduling & Community Management]
    end
    
    subgraph "Creative Support"
        GD[Cyril Kwame<br/>Graphic Designer<br/>Social Media Graphics & Brand Identity]
        MD[Prince Cyprian<br/>Motion Designer<br/>Video Content & Animations]
        PD[Prince Osei<br/>Product Designer<br/>UI/UX Marketing Visuals]
    end
    
    subgraph "Support Network"
        SN[Support Team<br/>Doreen, Jude, Rosalinda<br/>Jessica, Mimi, Ella, Louis, Mavelli<br/>Awareness & Sharing Crew]
    end
    
    CMO --> MG
    CMO --> DM
    CMO --> SM
    
    CMO -.-> GD
    CMO -.-> MD
    CMO -.-> PD
    
    MG <--> DM
    MG <--> SM
    MG <--> GD
    
    DM <--> SM
    GD <--> MD
    
    CMO -.-> SN
    
    classDef cmo fill:#E91E63,stroke:#8E24AA,stroke-width:3px,color:#fff
    classDef core fill:#8E24AA,stroke:#E91E63,stroke-width:2px,color:#fff
    classDef creative fill:#10B981,stroke:#065F46,stroke-width:2px,color:#fff
    classDef support fill:#F59E0B,stroke:#92400E,stroke-width:2px,color:#fff
    
    class CMO cmo
    class MG,DM,SM core
    class GD,MD,PD creative
    class SN support
```

### 2. Marketing Workflow & Communication Flow
Shows how tasks flow between team members and communication patterns.

```mermaid
flowchart LR
    subgraph "Strategy & Planning"
        S1[Weekly Strategy Review]
        S2[Content Calendar Approval]
        S3[Campaign Planning]
    end
    
    subgraph "Content Creation"
        C1[Blog Writing]
        C2[Caption Creation]
        C3[Graphic Design]
        C4[Video/Animation]
        C5[UI/UX Mockups]
    end
    
    subgraph "Execution & Publishing"
        E1[Post Scheduling]
        E2[WhatsApp Engagement]
        E3[Community Management]
        E4[Metrics Tracking]
    end
    
    subgraph "Support & Amplification"
        A1[Content Sharing]
        A2[Engagement Boost]
        A3[Referral Drives]
    end
    
    S1 --> S2
    S2 --> S3
    S3 --> C1
    S3 --> C2
    S3 --> C3
    S3 --> C4
    S3 --> C5
    
    C1 --> E1
    C2 --> E1
    C3 --> E1
    C4 --> E1
    
    E1 --> E2
    E2 --> E3
    E3 --> E4
    
    E1 --> A1
    A1 --> A2
    A2 --> A3
    
    classDef strategy fill:#E91E63,stroke:#8E24AA,stroke-width:2px,color:#fff
    classDef content fill:#8E24AA,stroke:#E91E63,stroke-width:2px,color:#fff
    classDef execution fill:#10B981,stroke:#065F46,stroke-width:2px,color:#fff
    classDef support fill:#F59E0B,stroke:#92400E,stroke-width:2px,color:#fff
    
    class S1,S2,S3 strategy
    class C1,C2,C3,C4,C5 content
    class E1,E2,E3,E4 execution
    class A1,A2,A3 support
```

### 3. Weekly Activity Schedule
Visual representation of the weekly task distribution across team members.

```mermaid
gantt
    title TWiST Marketing Team Weekly Schedule
    dateFormat X
    axisFormat %a
    
    section Tina (CMO)
    Calendar Approval     :active, tina1, 0, 1
    Partner Meetings      :tina2, 1, 2
    Strategy Review       :tina3, 2, 3
    Design Approval       :tina4, 3, 4
    PR Follow-ups         :tina5, 4, 5
    KPI Review           :tina6, 5, 6
    Next Week Planning   :tina7, 6, 7
    
    section Margaret (Growth)
    WhatsApp Monday      :active, marg1, 0, 1
    Metrics Check        :marg2, 1, 2
    WhatsApp Wednesday   :marg3, 2, 3
    Execution Oversight  :marg4, 3, 4
    WhatsApp Friday      :marg5, 4, 5
    Content Feedback     :marg6, 5, 6
    Calendar Prep        :marg7, 6, 7
    
    section Ayoola (Content)
    Blog Outline         :active, ayo1, 0, 1
    Caption Writing      :ayo2, 1, 2
    Blog Writing         :ayo3, 2, 3
    Blog Editing         :ayo4, 3, 4
    Blog Publishing      :ayo5, 4, 5
    Social Monitoring    :ayo6, 5, 6
    Ideas Drafting       :ayo7, 6, 7
    
    section Betty (Social Media)
    Post Scheduling      :active, betty1, 0, 1
    Comment Engagement   :betty2, 1, 2
    Post Scheduling      :betty3, 2, 3
    Message Replies      :betty4, 3, 4
    Engagement Posts     :betty5, 4, 5
    Platform Monitoring  :betty6, 5, 6
    Caption Drafting     :betty7, 6, 7
```

### 4. Accountability & Responsibility Matrix
Detailed view of who is responsible for what tasks.

```mermaid
graph TB
    subgraph "Strategic Level"
        T1[Weekly Calendar Approval<br/>📅 Tina]
        T2[Growth KPI Monitoring<br/>📊 Tina]
        T3[Brand Campaign Leadership<br/>🎯 Tina]
        T4[Partnership Pitching<br/>🤝 Tina]
    end
    
    subgraph "Operational Level"
        M1[Weekly Marketing Operations<br/>⚙️ Margaret]
        M2[WhatsApp Engagement 3x/week<br/>💬 Margaret]
        M3[Weekly Performance Metrics<br/>📈 Margaret]
        A1[Blog Writing 1x/week<br/>✍️ Ayoola]
        A2[Social Media Captions<br/>💭 Ayoola]
        A3[Storytelling Campaigns<br/>📖 Ayoola]
        B1[Multi-platform Scheduling<br/>⏰ Betty]
        B2[24hr Response Time<br/>⚡ Betty]
        B3[WhatsApp Broadcast Updates<br/>📢 Betty]
    end
    
    subgraph "Creative Level"
        C1[Social Graphics 3x/week<br/>🎨 Cyril]
        C2[Brand Identity Maintenance<br/>🏷️ Cyril]
        C3[Campaign Flyers<br/>📰 Cyril]
        P1[Videos/Animations 1-2x/week<br/>🎬 Prince C.]
        P2[Content Repurposing<br/>♻️ Prince C.]
        O1[UI/UX Marketing Visuals<br/>🖥️ Prince O.]
        O2[Feature Highlight Mockups<br/>✨ Prince O.]
    end
    
    subgraph "Support Level"
        S1[Like & Share All Posts<br/>👍 Support Network]
        S2[Campaign Launch Awareness<br/>📣 Support Network]
        S3[Referral Drive Participation<br/>🔄 Support Network]
    end
    
    T1 --> M1
    T2 --> M3
    T3 --> A3
    T4 --> M1
    
    M1 --> A1
    M1 --> B1
    M2 --> B3
    M3 --> T2
    
    A1 --> B1
    A2 --> B1
    A3 --> C1
    
    B1 --> S1
    B2 --> S2
    
    C1 --> P1
    C2 --> O1
    C3 --> S2
    
    classDef strategic fill:#E91E63,stroke:#8E24AA,stroke-width:3px,color:#fff
    classDef operational fill:#8E24AA,stroke:#E91E63,stroke-width:2px,color:#fff
    classDef creative fill:#10B981,stroke:#065F46,stroke-width:2px,color:#fff
    classDef support fill:#F59E0B,stroke:#92400E,stroke-width:2px,color:#fff
    
    class T1,T2,T3,T4 strategic
    class M1,M2,M3,A1,A2,A3,B1,B2,B3 operational
    class C1,C2,C3,P1,P2,O1,O2 creative
    class S1,S2,S3 support
```

### 5. WhatsApp Engagement Schedule
Visual representation of the 3x weekly WhatsApp engagement plan.

```mermaid
journey
    title Weekly WhatsApp Engagement Plan
    section Monday
        Motivational Post        : 5: Margaret, Betty
        Beauty Tip              : 4: Margaret, Betty
        TWiST App Link          : 5: Margaret, Betty
        Content Review          : 3: Tina
    section Wednesday
        Provider Spotlight      : 5: Margaret, Betty
        User Testimonial        : 4: Margaret, Betty
        Engagement Check        : 3: Margaret
    section Friday
        Weekly Wrap-up          : 5: Margaret, Betty
        Special Offer           : 4: Margaret, Betty
        Promo Announcement      : 5: Margaret, Betty
        Weekend Planning        : 2: Margaret
```

## 🎨 Role Color Coding System

| Role Level | Color | Members | Responsibilities |
|------------|-------|---------|-----------------|
| **Strategic** | Pink (#E91E63) | Tina (CMO) | Strategy, approvals, partnerships, KPIs |
| **Core Operational** | Purple (#8E24AA) | Margaret, Ayoola, Betty | Campaign execution, content creation, engagement |
| **Creative Support** | Green (#10B981) | Cyril, Prince C., Prince O. | Graphics, videos, UI/UX support |
| **Support Network** | Orange (#F59E0B) | 8 Support Members | Awareness, sharing, referral participation |

## 📋 Key Accountabilities by Role

### 🎯 Tina Delasi - CMO
- **Weekly Tasks**: Calendar approval, KPI monitoring, partner meetings
- **Strategic**: Brand campaigns, partnership pitches, PR follow-ups
- **Team Management**: Weekly intern check-ins, design approvals

### 📈 Margaret - Marketing & Customer Growth  
- **Operations**: Weekly marketing coordination, execution oversight
- **Engagement**: WhatsApp group management (3x/week), metrics reporting
- **Collaboration**: Content planning with Ayoola, team coordination

### ✍️ Ayoola - Digital Marketing Content Specialist
- **Content Creation**: 1 blog post/week, social media captions
- **Storytelling**: Brand narrative campaigns, trend content
- **Collaboration**: Working with Tina on storytelling initiatives

### 📱 Betty - Social Media Management Intern
- **Scheduling**: Multi-platform post scheduling per calendar
- **Community**: 24-hour response time, WhatsApp broadcasts
- **Engagement**: Comment management, message replies

### 🎨 Creative Team (Cyril, Prince C., Prince O.)
- **Cyril**: 3 social graphics/week, brand identity, promo flyers
- **Prince C.**: 1-2 videos/animations weekly, content repurposing
- **Prince O.**: UI/UX marketing visuals, feature highlight mockups

### 🤝 Support Network (8 Members)
- **Engagement**: Like, share, comment on major posts
- **Awareness**: Help spread campaign launches
- **Referrals**: Participate in referral drives when active

## ⏰ Weekly Activity Flow

| Day | Focus Areas | Key Deliverables |
|-----|-------------|-----------------|
| **Monday** | Planning & Content Start | Calendar approval, WhatsApp post, blog outline |
| **Tuesday** | Collaboration & Metrics | Partner meetings, performance check, content creation |
| **Wednesday** | Mid-week Execution | Strategy review, WhatsApp spotlight, blog writing |
| **Thursday** | Approval & Finalization | Design approval, content completion, message management |
| **Friday** | Publishing & Wrap-up | PR follow-ups, WhatsApp wrap-up, blog publishing |
| **Saturday** | Review & Analysis | KPI review, content feedback, performance monitoring |
| **Sunday** | Preparation | Next week planning, template prep, idea generation |

## 🔄 Communication Patterns

### Primary Communication Flows
1. **Strategic Direction**: Tina → Core Team
2. **Content Collaboration**: Margaret ↔ Ayoola ↔ Betty  
3. **Creative Requests**: Core Team → Creative Support
4. **Approval Process**: Creative → Tina → Publishing
5. **Support Amplification**: Published Content → Support Network

### Meeting Schedule
- **Weekly Team Check-in**: Tina with all interns
- **Strategy Sessions**: Tina and Margaret
- **Content Planning**: Margaret and Ayoola
- **Creative Briefs**: As needed with design team

## 📅 Google Workspace Integration

### Calendar Setup Instructions
1. Create "TWiST Marketing Tasks" calendar
2. Add recurring events for each role's duties
3. Set reminders: 30min popup + 1 day email
4. Color code by person: Tina (blue), Margaret (green), Ayoola (yellow), etc.
5. Share calendar with team members

### Recurring Task Examples
- **Ayoola**: "Blog Draft Due" - Every Monday 10AM
- **Betty**: "Post Scheduling" - Daily 9AM
- **Margaret**: "WhatsApp Post" - Monday/Wednesday/Friday 11AM
- **Cyril**: "Graphics Delivery" - Monday/Wednesday/Friday 2PM

## 📊 Success Metrics & KPIs

### Growth Indicators
- **Follower Growth**: Monthly tracking across platforms
- **Engagement Rate**: Weekly analysis of likes, comments, shares
- **App Downloads**: Attributed to marketing campaigns
- **WhatsApp Engagement**: Response rates and click-throughs

### Content Performance
- **Blog Traffic**: Weekly page views and time on page
- **Social Media Reach**: Platform-specific metrics
- **Video Performance**: View rates and completion percentages
- **Campaign ROI**: Lead generation and conversion tracking

## 🚀 Usage Instructions

### GitHub Integration
Copy chart code blocks into GitHub README.md files for automatic rendering.

### Project Management Tools
- **Asana/Monday.com**: Import task structure
- **Slack**: Use charts for team onboarding
- **Google Workspace**: Reference for calendar setup

### Team Documentation
- Onboarding new team members
- Quarterly strategy reviews  
- Client presentations
- Accountability tracking

---

*Last updated: January 2024*
*Based on TWiST Marketing Team Accountability Structure document*