# ⚙️ Functional Features

---

## 🍳 1. Recipe Discovery

Dinder’s recipe discovery experience is designed to be **exploratory, social, and rewarding** — not just a swipe deck.

### 🧭 Browsing & Exploration
- Browse by category (Breakfast, Dinner, Quick Meals, etc.)
- Search by keyword, ingredient, or cuisine  
- Filter by:
  - Dietary preference (vegetarian, vegan, low-carb, etc.)
  - Cooking time
  - Cost level
  - Difficulty
- “Inspiration Feed” combining trending and recommended recipes
- Swipe interaction for rapid exploration (Tinder-style)
- Detailed recipe view with:
  - Ingredients, instructions, nutrition, and cost estimate
  - Creator profile link (see community section below)

#### 🤖 Smart Search & Constraints
- Users can define **weekly planning constraints**:
  - 💰 **Budget limit** (e.g. “Max 800 NOK for 5 dinners”)
  - 🥦 **Dietary goals** (e.g. vegetarian, high protein, low carb)
  - 🚫 **Allergies / ingredient exclusions**
- Dinder’s backend will:
  - Search and rank recipes matching constraints
  - Estimate total cost via grocery API pricing
  - Suggest combinations that **maximize reuse** and stay **under budget**
- Visual recipe badges:
  - `Budget-friendly`
  - `High Protein`
  - `Low Waste`
- Planned: *“Adjust Plan”* button → dynamically re-optimize recipes if user changes budget or diet mid-week

---

### ❤️ Engagement & Personalization
- Like, save, or comment on recipes  
- Follow favorite creators or cuisines  
- Personalized recipe feed based on:
  - Past likes  
  - Diet preferences  
  - Ingredients in current pantry  
- “Recommended for You” section powered by user data + popularity metrics

---

### 🧑‍🍳 Community & Contribution
- Any registered user can **submit recipes** with:
  - Title, description, images, ingredients, and steps  
  - Tags (cuisine, diet, cost level)  
  - Optional embedded video (YouTube/TikTok)
- Community moderation / reporting for quality assurance  
- Creator profiles include:
  - Username, avatar, bio, total likes, followers
- Option to “follow creator” → adds their recipes to user feed

---

### ⭐ Rating & Discovery Algorithm
- Each recipe has a **composite score**:
  - Likes 👍  
  - Saves 📁  
  - Add-to-plan frequency 🗓️  
  - Grocery order conversions 🛒  
  - Creator trust score (based on history and user reports)
- Weekly featured lists:
  - “Top Rated This Week”
  - “Rising Creators”
  - “Community Favorites”
- Algorithms balance freshness and popularity to keep the feed diverse

---

### 💸 Creator Incentive Program
- Creators and influencers can **earn commission** when:
  1. A user adds their recipe to a weekly plan, **and**  
  2. That recipe results in a grocery purchase through Dinder’s integration
- Referral tracking via:
  - Recipe ID ↔ grocery cart metadata
  - User conversion events
- Creator dashboard includes:
  - Views, likes, saves, purchases  
  - Estimated earnings and payouts  
- Long-term: support affiliate partnerships with grocery brands or sponsored ingredients  

---

## 🗓️ 2. Weekly Meal Planner

The weekly planner is where **swiped or selected recipes** are transformed into a practical, optimized 7-day meal plan.

### 🧮 Core Functionality
- Automatically place selected recipes into a **7-day calendar view**
- Drag-and-drop or manual adjustment per day
- Edit serving sizes
- Swap or remove recipes
- View summary of total prep time and servings
- Syncs directly with grocery list and optimization engine

---

### 🧮 Budget & Diet Optimization
- Users can enter:
  - Weekly **budget cap**
  - **Dietary profile** (e.g. high-protein vegetarian)
  - Household size
- Planner optimization engine:
  1. Aggregates recipe costs and nutrition data  
  2. Prioritizes reuse of existing ingredients  
  3. Replaces recipes exceeding budget or nutrition constraints
- Live feedback panel:
  - 💰 *Total estimated cost* vs. budget  
  - 🍽️ *Calories / macros* per day & week  
  - 🧾 *Ingredient reuse efficiency (%)*  
- Color indicators:
  - 🟩 Within budget  
  - 🟧 Near budget  
  - 🟥 Over budget  
- “Refine Plan” button → regenerate optimized combinations

---

# 3. 🛒 Grocery Integration

## Overview
The Grocery Integration connects Dinder’s weekly meal planner to real grocery services so users can **order all ingredients with one click**.  
The goal is to make grocery shopping effortless, cost-transparent, and directly linked to a user’s optimized meal plan.

---

## Objectives
- Automatically create a **complete grocery list** from the user’s weekly plan  
- Ensure the list meets **budget and dietary goals**  
- Allow users to **review and confirm** items before checkout  
- Enable **direct ordering** through partners such as Oda (and later other retailers)  
- Provide **price visibility** and help users make cost-efficient choices  

---

## Core Features

### 🧾 1. Grocery List Generation
- Combine ingredients from all selected recipes  
- Detect duplicates and adjust for serving sizes  
- Merge overlapping ingredients (e.g., two recipes both using onions)  
- Categorize items by grocery section (produce, dairy, dry goods, etc.)  

### 💰 2. Budget Tracking
- Estimate total weekly grocery cost  
- Show whether the plan is within, near, or over the user’s defined budget  
- Provide an editable list so users can remove or swap expensive items  
- Visual indicators for cost (🟩 within, 🟧 near, 🟥 over)

### 🌍 3. Retailer Integration
- Allow checkout through partner grocery services  
- Start with **Oda** integration (via deeplink or partnership API)  
- Support export of grocery list (PDF, CSV) for users outside supported regions  
- Long-term: multiple retailers with price comparison  

### ♻️ 4. Ingredient Reuse & Substitutions
- Highlight recipes that reuse ingredients already planned or in the pantry  
- Suggest substitutes when items are unavailable, cheaper, or fit better with diet goals  
- Tag eco-friendly or local alternatives where applicable  

### 🔔 5. User Interaction
- “Review and Order” page showing summary, total cost, and substitutions  
- Option to lock or remove specific items before checkout  
- Notifications if prices change or items become unavailable  

---

## Extended Goals
- **Dynamic pricing:** real-time price updates from retailers  
- **Compare retailers:** show potential savings if ordering from another store  
- **Smart refill reminders:** detect recurring items and suggest automatic restock  
- **Promotions & coupons:** integrate partner offers or sponsored items  
- **Sustainability tracking:** show estimated CO₂ or waste savings from optimized plans  

---

## Value
- Saves users time by eliminating manual grocery planning  
- Strengthens partnerships with grocery retailers  
- Enables new revenue streams (affiliate, sponsorships, commissions)  
- Adds a measurable sustainability and budget-efficiency component  

---

