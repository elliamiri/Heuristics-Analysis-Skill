# Quick Reference Guide: Figma Heuristic Analysis Skill

## How to Trigger the Skill

Simply say one of these phrases to Claude:
- **"Do a heuristic analysis"**
- "Run a heuristic evaluation on this Figma prototype"
- "Evaluate this design against Nielsen's heuristics"
- "Perform a usability heuristic review"

---

## What Claude Will Ask You

Once triggered, Claude will gather the following information:

### 1. **Figma Prototype URL** (Required)
Provide the full Figma link to your prototype.

**Example:** `https://www.figma.com/design/ABC123/My-Prototype`

### 2. **Product/Audience Context** (Required)
Tell Claude:
- What is the product/feature?
- Who is the target audience?
- Any relevant business goals or constraints?

**Example:** *"This is a developer portal showing AI product entitlements and usage. Target audience is developers and team managers at Intuit."*

### 3. **Specific User Flow** (Optional)
If you want to focus on specific pages or flows, mention them.

**Example:** *"Focus on the My Entitlement, Team Entitlement, and Usage & Cost pages"*

### 4. **Jobs-to-be-Done (JTBD)** (Critical)
Claude will ask: **"What are the primary jobs users are trying to accomplish?"**

Be specific about:
- The main tasks users need to complete
- Whether these are validated with users or assumptions from stakeholders

**Example:** *"Primary jobs are monitoring spend and requesting access. These are assumptions from our conversation with the designer - we haven't validated with users yet."*

---

## What You'll Get

### Automatic Output: **Excel Spreadsheet** (.xlsx)

Claude will always generate a comprehensive spreadsheet with **3 sheets**:

#### **Sheet 1: Flow Analysis**
- Holistic findings across the entire user journey
- Cognitive load analysis (memory load, scanning inefficiency, unclear affordances)
- Cross-page issues

#### **Sheet 2: Screen Analysis**
- Page-by-page findings
- Specific UI elements and issues
- Organized by screen

#### **Sheet 3: Summary**
- Breakdown by Nielsen's 10 heuristics
- Count of Critical/Moderate/Minor findings per heuristic
- Top recommendation for each

**Color Coding:**
- 🔴 **Red** = Critical (blocks task completion or requires significant cognitive load)
- 🟠 **Orange** = Moderate (adds confusion but doesn't block critical tasks)
- 🟡 **Yellow** = Minor (polish items, placement adjustments)

### Optional Output: **HTML Report**

After generating the spreadsheet, Claude will ask:

> *"Would you like me to also create an interactive HTML report for presentation purposes?"*

**If you say yes**, you'll get:
- Executive summary with key metrics
- Interactive tabs (Flow Analysis, Screen Analysis, Summary by Heuristic)
- Color-coded severity indicators
- Professional formatting for stakeholder presentations

**If you say no**, you'll just have the spreadsheet (which is usually sufficient for working sessions).

---

## Example Conversation Flow

**You:** Do a heuristic analysis

**Claude:** I'd be happy to help with a heuristic analysis using Nielsen's 10 usability heuristics. To get started, I need:
1. The Figma prototype URL
2. Context about the product and target audience
3. (Optional) Any specific user flow you'd like me to focus on
4. What are the primary jobs users are trying to accomplish? Have you spoken with users, or are these assumptions from the design team?

**You:** [Figma URL]

It's an AI products portal for developers and managers. They can see what AI products they're entitled to, monitor usage and costs, and request access increases.

Primary jobs: Monitor spend and request access to products. These are assumptions based on conversations with the design team - not validated with users yet.

Focus on: My Entitlement, Team Entitlement, and Usage & Cost pages.

**Claude:** Got it. Since we're working from assumptions about JTBD, I'll flag areas where user research would help validate the design decisions. Let me analyze the prototype now.

[Claude analyzes and generates spreadsheet]

**Claude:** I've completed the heuristic analysis and generated a comprehensive spreadsheet with 23 findings across Flow Analysis and Screen Analysis. Would you like me to also create an interactive HTML report for presentation purposes?

**You:** No, the spreadsheet is fine.

**Claude:** [Provides spreadsheet] The analysis is complete. Let me know if you'd like me to dive deeper into any specific findings or help prioritize fixes.

---

## Understanding Your Findings

### Severity Levels

**🔴 Critical Issues**
- **Block task completion** (e.g., missing toggle affordance prevents assigning products)
- **Require significant cognitive load** to infer what to do
- **Priority:** Fix immediately

**🟠 Moderate Issues**
- **Add confusion** but don't block primary tasks (e.g., unclear color coding, suboptimal card organization)
- **Cause friction** in the experience
- **Priority:** Should address, but not urgent

**🟡 Minor Issues**
- **Small polish items** (e.g., placement adjustments, missing required field indicator)
- **Don't materially impact** task completion
- **Priority:** Nice-to-have improvements

### Finding Structure

Each finding includes:

1. **Screen/Area**: Where the issue occurs
2. **UI Element**: Specific component or section
3. **Heuristic Violated**: Which Nielsen principle (#1-10)
4. **Description**: What the problem is and why it matters
5. **Cognitive Load Type** (if applicable): Memory load, scanning inefficiency, unclear affordance, etc.
6. **Recommendation**: Specific, actionable fix
7. **Example/Best Practice**: Real-world reference

---

## Tips for Best Results

### ✅ Do:
- **Be specific about JTBD**: The more clarity on primary user jobs, the better Claude can prioritize findings
- **Acknowledge assumptions**: If you haven't validated with users, say so - Claude will flag research gaps
- **Focus on key flows**: Instead of "analyze everything," specify which pages/flows matter most
- **Share context**: Mention if there are existing design systems, technical constraints, or business goals

### ❌ Don't:
- **Don't expect perfection on first try**: Review findings and provide feedback - Claude can refine
- **Don't assume Claude knows internal patterns**: Mention Intuit Design System, common DevX portal conventions, etc.
- **Don't treat all findings equally**: Use severity levels to prioritize - not everything needs fixing now

---

## After You Get Your Findings

### What to do next:

1. **Review for accuracy**: Are findings grounded in actual UI issues?
2. **Validate severity**: Do Critical findings actually block tasks? Are Moderate findings correctly categorized?
3. **Prioritize**: Focus on Critical issues first, especially those tied to primary JTBD
4. **Share with team**: Use the spreadsheet for working sessions, HTML report (if generated) for stakeholder presentations
5. **Flag research gaps**: If findings highlight assumptions, consider user research to validate

### You can ask Claude to:
- **Dive deeper**: "Explain the cognitive load issue on the Team Entitlement page in more detail"
- **Refine findings**: "I disagree with this severity rating - this doesn't block task completion"
- **Prioritize**: "Which 3 findings should we fix first based on impact?"
- **Generate recommendations**: "What's the specific UI change for fixing the toggle affordance issue?"

---

## Common Questions

**Q: What if Claude's findings don't match what I'm seeing?**
A: Provide specific feedback. Claude learns from your corrections and will refine the analysis.

**Q: Can I use this for non-Figma prototypes?**
A: This skill is specifically built for Figma prototypes. For other tools, you'd need a different approach.

**Q: What if I don't have JTBD validated with users?**
A: That's fine! Just tell Claude they're assumptions. Claude will flag areas where user research would help validate design decisions.

**Q: How long does the analysis take?**
A: Typically 3-5 minutes for a 3-5 page prototype. Larger prototypes take longer.

**Q: Can I rerun the analysis after making changes?**
A: Yes! Just trigger the skill again with the updated Figma link.

---

## Key Principles This Skill Embodies

Based on Elnaz's research methodology:

✅ **JTBD-driven**: Severity based on impact to primary user jobs
✅ **Evidence-based**: Prescribe when there's evidence, suggest when there's uncertainty  
✅ **Balanced**: Starts with what works, not just what's broken
✅ **Specific**: Grounded in actual UI elements and mental models
✅ **Research-aware**: Flags gaps where user validation is needed

---

**Questions or issues with the skill?** Provide Claude with specific examples of findings you disagree with, and the skill can be further refined to match your evaluation approach.
