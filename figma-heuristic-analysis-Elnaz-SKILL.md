# Figma Heuristic Analysis Skill

## Purpose
Conduct comprehensive usability evaluations of Figma prototypes using Nielsen's 10 Usability Heuristics. Delivers actionable insights through both structured data (spreadsheet) and visual presentation (interactive HTML).

## When to Use This Skill
Trigger this skill when the user requests a "heuristic analysis," "usability evaluation," "heuristic review," or similar UX evaluation of a Figma prototype.

**Triggering phrases include:**
- "Do a heuristic analysis"
- "Run a heuristic evaluation on this Figma prototype"
- "Evaluate this design against Nielsen's heuristics"
- "Perform a usability heuristic review"

## Required Information

If the user triggers the skill without providing complete information, ask for the following in a conversational manner:

1. **Figma Prototype URL** (REQUIRED)
   - The full Figma prototype link or file URL
   
2. **Product/Audience Context** (REQUIRED)
   - What is the product/feature?
   - Who is the target audience?
   - Any relevant business goals or constraints?

3. **Specific User Flow/Task** (OPTIONAL)
   - Is there a particular user journey to focus on (e.g., "checkout flow", "onboarding")?
   - If not provided, evaluate the entire prototype

4. **Jobs-to-be-Done (JTBD) Understanding** (CRITICAL)
   - Ask: "What are the primary jobs users are trying to accomplish with this product?"
   - Ask: "Have you spoken with users, or are these assumptions from the design team/stakeholders?"
   - If assumptions: Note this in findings and flag areas where user research would validate or invalidate design decisions
   - Primary jobs inform which issues are critical vs. minor

## Nielsen's 10 Usability Heuristics (Reference)

For your evaluation, use these heuristics as the framework:

1. **Visibility of System Status** - Keep users informed about what's going on through appropriate feedback
2. **Match Between System and Real World** - Speak the users' language with familiar concepts
3. **User Control and Freedom** - Provide exits for mistaken actions (undo/redo)
4. **Consistency and Standards** - Follow platform and industry conventions
5. **Error Prevention** - Prevent problems from occurring in the first place
6. **Recognition Rather Than Recall** - Minimize memory load with visible options
7. **Flexibility and Efficiency of Use** - Provide shortcuts for expert users
8. **Aesthetic and Minimalist Design** - Avoid irrelevant or rarely needed information
9. **Help Users Recognize, Diagnose, and Recover from Errors** - Clear error messages with solutions
10. **Help and Documentation** - Provide searchable, contextual help when needed

## Key Evaluation Focus Areas

Beyond the standard heuristics, pay special attention to:

### Affordances & Interaction Clarity
- Do interactive elements look interactive? (toggles vs. checkboxes, buttons vs. static text)
- Is the interaction model immediately clear, or does it require inference?
- **Critical when**: Unclear affordances block task completion or require significant cognitive load to figure out

### Visual Organization & Information Architecture
- Does the organization match users' mental models?
- Are items grouped/ordered in a way that supports efficient scanning?
- Example: If users think in terms of "cost type" (fixed vs. usage-based), organize by cost type
- **Moderate when**: Poor organization causes scanning inefficiency but doesn't block tasks

### Color Coding & Visual Semantics
- Do colors have consistent semantic meaning across the interface?
- Are color codes explained or self-evident?
- Does the same color mean different things on different pages?
- **Moderate when**: Inconsistent color coding creates confusion but tasks can still be completed

### Gestalt Principles & Visual Hierarchy
- Are relationships between elements visually clear? (manager vs. reports, parent vs. child items)
- Does visual grouping (proximity, similarity, enclosure) support understanding?
- **Moderate/Critical depending on**: Whether unclear relationships block understanding of critical information

### Required Field Indicators
- Are required fields clearly marked?
- **Minor typically**, but can be moderate if it leads to form submission errors

### Navigation & Pagination Patterns
- Does the interaction pattern (scroll vs. pagination, tabs vs. pages) support the task?
- **Suggest alternatives** when current pattern may not serve user needs, but acknowledge lack of hard evidence

## Two-Phase Analysis Workflow

### Phase 1: Holistic User Flow Analysis
**Focus: Cognitive load and end-to-end experience**

1. Use Figma MCP tools to access the prototype
2. Map the complete user journey from entry to completion
3. Identify cognitive load points with **specificity**:
   - **Unclear organization**: Does the current organization align with users' mental models? (e.g., users expect grouping by cost type, but cards are randomly ordered → inefficient scanning)
   - **Missing affordances**: Are interactive elements clearly clickable/toggleable? (e.g., checkbox that should be toggle, button that doesn't look clickable)
   - **Inconsistent color coding**: Do colors have semantic meaning that's consistent across pages? (e.g., red on page 1 means X, but red on page 3 means Y)
   - **Information fragmentation**: Do users need to hold information in working memory across pages?
   - **Unclear visual relationships**: Are hierarchies and groupings visually clear? (Use Gestalt principles: proximity, similarity, closure)
4. Note flow-level heuristic violations that span multiple screens
5. Document transition issues, navigation problems, and flow coherence

**Important**: For each cognitive load finding, specify:
- What mental model users likely have
- Why the current design conflicts with or doesn't support that mental model
- Whether this causes scanning inefficiency, memory load, or both

### Phase 2: Individual Screen Analysis
**Focus: Screen-level heuristic violations**

1. Analyze each key screen/frame individually
2. Evaluate against all 10 Nielsen heuristics
3. Identify specific UI elements that violate principles
4. Document findings with:
   - Screen name/identifier
   - Heuristic violated
   - Specific element/issue
   - Severity (color-coded)
   - Recommendation
   - Example/best practice

## Severity Color Coding

Use this consistent color scheme across both outputs:

- 🔴 **RED (Critical)** - **Blocks task completion** OR adds **significant cognitive load** to infer what to do (e.g., unclear affordances, missing critical feedback)
- 🟠 **ORANGE (Moderate)** - Adds confusion or friction but **does not block a critical task** (e.g., unclear color coding, suboptimal organization, missing but non-essential information)
- 🟡 **YELLOW (Minor)** - Small polish items, placement adjustments, visual refinements that don't materially impact task completion

**Key Principle:** Severity is determined by **impact on primary JTBD**, not by how "wrong" something looks. If users can't complete their primary jobs, it's critical. If they can complete jobs but with unnecessary confusion, it's moderate.

## Output Format

Generate TWO deliverables:

### 1. Spreadsheet (.xlsx) - ALWAYS GENERATED AUTOMATICALLY
Create a structured spreadsheet with the following columns:

**Sheet 1: Flow Analysis**
- Phase (Flow Analysis)
- Finding (description of the issue)
- Cognitive Load Type (if applicable)
- Heuristic(s) Violated (can be multiple)
- Severity (Critical/Moderate/Minor with color coding)
- Recommendation (what to do)
- Example/Best Practice (reference or illustration)

**Sheet 2: Screen Analysis**
- Screen Name
- UI Element/Area
- Heuristic Violated
- Finding (description)
- Severity (Critical/Moderate/Minor with color coding)
- Recommendation (what to do)
- Example/Best Practice

**Sheet 3: Summary**
- Heuristic name
- Total findings count
- Critical count
- Moderate count
- Minor count
- Top recommendation

### 2. Interactive HTML Artifact - OPTIONAL (ASK USER FIRST)
**After generating the spreadsheet, ask the user:** "Would you like me to also create an interactive HTML report for presentation purposes?"

If yes, create a polished, interactive HTML report with:

**Structure:**
- Executive summary with key metrics
- Phase 1: Flow Analysis section
  - Journey map visualization (if applicable)
  - Cognitive load callouts
  - Flow-level findings
- Phase 2: Screen-by-Screen findings
  - Organized by heuristic or by screen (use best judgment)
  - Color-coded severity indicators
  - Expandable/collapsible sections for readability
- Summary dashboard
  - Heuristic violation breakdown
  - Severity distribution
  - Priority recommendations

**Design requirements:**
- Professional, scannable layout
- Color-coded severity (red/orange/yellow)
- Interactive elements (tabs, accordions, or filters)
- Responsive design
- Clear typography hierarchy

## Accessing Figma Prototypes

Use the Figma MCP tools to access the prototype:

1. Load the `Figma:get_design_context` or `Figma:get_metadata` tool to retrieve prototype structure
2. Use `Figma:get_screenshot` for visual reference if needed
3. Navigate through frames systematically
4. Extract text, component names, and interaction flows

**Important:** Always call `tool_search` first to load Figma tools before using them, as they are deferred tools.

## Example Workflow

```
User: "Do a heuristic analysis"

Claude: "I'd be happy to help with a heuristic analysis using Nielsen's 10 usability heuristics. To get started, I need:

1. The Figma prototype URL
2. Context about the product and target audience
3. (Optional) Any specific user flow you'd like me to focus on
4. What are the primary jobs users are trying to accomplish? Have you spoken with users, or are these assumptions from the design team?

Could you provide the prototype link and tell me about the product?"

User: [provides URL] "It's an AI products portal for developers and managers to see their entitlements and usage. Primary jobs are monitoring spend and requesting access. These are assumptions from our conversation with the designer - we haven't validated with users yet."

Claude: "Got it. Since we're working from assumptions about JTBD, I'll flag areas where user research would help validate the design decisions. Let me analyze the prototype now."

[loads Figma tools, analyzes prototype in two phases, generates findings that start with what works, then identify specific issues grounded in mental models, affordances, and visual clarity]
```

## Best Practices

1. **Start with what works** - Before listing issues, acknowledge what's done well. This builds credibility and shows balanced evaluation.

2. **Be specific about cognitive load** - Don't just say "adds cognitive load." Explain:
   - What mental model users likely have
   - Why the current design doesn't support it
   - The specific consequence (scanning inefficiency, memory burden, unclear affordance)

3. **Ground findings in actual UI elements** - Always specify:
   - Exact screen/page
   - Specific UI element or area
   - What's unclear or problematic about it

4. **Evidence-based recommendations**:
   - **Prescribe** when there's **enough evidence** that current state doesn't work or will cause pain (e.g., "change to toggle switch")
   - **Suggest** when there **isn't enough evidence** but you (the SME/researcher) think this is a safer option (e.g., "consider scroll instead of pagination")
   - Format: "Improve affordance by changing to toggle switch" (combines principle + specific solution)

5. **JTBD lens on severity**:
   - Before marking something critical/moderate/minor, ask: "Does this block or significantly impede a primary job?"
   - If yes → Critical
   - If it causes confusion but doesn't block jobs → Moderate
   - If it's polish or optimization → Minor

6. **Flag research gaps** - When findings are based on assumptions (not user research), note it:
   - "Are the cards shown above what the user wants to see? (need to understand actual user needs and JTBD)"
   - This shows humility and indicates where validation is needed

7. **Use design principles explicitly**:
   - Reference Gestalt principles when relevant (proximity, similarity for visual grouping)
   - Call out affordance issues (toggles vs. checkboxes, clickability)
   - Note color coding semantics and consistency

8. **Don't over-index on minor issues** - Focus on what materially impacts task completion. Placement adjustments and small visual refinements are minor unless they create confusion.

9. **Tie to business/user context** - When possible, connect findings to the specific audience (developers, managers) and their mental models.

## Error Handling

- If Figma URL is invalid or inaccessible, ask the user to verify permissions and sharing settings
- If the prototype is very large (100+ screens), ask if the user wants to focus on specific flows
- If context is too vague, ask clarifying questions about user goals and tasks

## Skill Limitations

- This skill evaluates against Nielsen's heuristics only (not WCAG, cognitive walkthroughs, or other frameworks)
- Analysis is based on prototype state at time of evaluation
- Cannot evaluate actual interaction behavior or performance metrics
- Recommendations are based on best practices, not user testing data

---

## Output Summary
After completing the analysis:
1. **Automatically generate and present the spreadsheet** with detailed findings matrix
2. **Ask the user** if they would like an interactive HTML report for stakeholder presentations
3. If yes, generate the HTML artifact

Offer to dive deeper into any specific heuristic, explain recommendations in detail, or help prioritize fixes based on severity and impact.
