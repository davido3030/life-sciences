# Meta-Analysis Figure Mockup Guide

## Typical Figures Required for a Meta-Analysis

### 1. PRISMA Flow Diagram
**Purpose**: Shows the study selection process from initial identification through final inclusion

**Key Elements**:
- Identification (database searches, registers, other sources)
- Screening (title/abstract review, duplicates removed)
- Eligibility assessment (full-text review)
- Final included studies
- Exclusion reasons at each stage

**BioRender Search Terms**: "PRISMA", "flow diagram", "systematic review flow", "study selection"

**Template Features to Look For**:
- Rectangular boxes for each stage
- Arrows showing flow direction
- Numbered boxes for study counts
- Side boxes for excluded studies with reasons

---

### 2. Forest Plot
**Purpose**: Visual display of individual study results and pooled effect estimate

**Key Elements**:
- Study names/authors on left axis
- Effect sizes (odds ratios, risk ratios, mean differences) with confidence intervals
- Squares representing individual studies (size proportional to weight)
- Diamond representing pooled effect
- Vertical line at null effect
- Heterogeneity statistics (I², τ², Q test)

**BioRender Search Terms**: "forest plot", "meta-analysis", "effect size", "confidence interval"

**Template Features to Look For**:
- Horizontal layout with study list
- Point estimates with error bars
- Diamond shape for summary estimate
- Grid or reference lines

---

### 3. Funnel Plot
**Purpose**: Assess publication bias by plotting effect size against study precision

**Key Elements**:
- X-axis: Effect size
- Y-axis: Standard error or precision (inverted)
- Individual studies as points
- Funnel-shaped confidence interval region
- Reference line for pooled effect

**BioRender Search Terms**: "funnel plot", "publication bias", "scatter plot", "meta-analysis bias"

**Template Features to Look For**:
- Inverted triangle/funnel shape
- Scatter plot format
- Symmetry reference lines
- Axis labels for effect and precision

---

### 4. Risk of Bias Assessment
**Purpose**: Display quality assessment across included studies

**Key Elements**:
- Studies listed in rows
- Risk of bias domains in columns (e.g., random sequence generation, allocation concealment, blinding, incomplete data, selective reporting)
- Color-coded cells (green=low risk, yellow=unclear, red=high risk)
- Summary graph showing percentages across studies

**BioRender Search Terms**: "risk of bias", "quality assessment", "study quality matrix", "bias assessment"

**Template Features to Look For**:
- Matrix/table layout
- Traffic light color scheme
- Multiple columns for different bias domains
- Summary bar chart

---

### 5. Subgroup Analysis Plot
**Purpose**: Compare effect sizes across different subgroups

**Key Elements**:
- Multiple forest plots organized by subgroup
- Subgroup labels
- Separate pooled estimates for each subgroup
- Test for subgroup differences (interaction p-value)

**BioRender Search Terms**: "subgroup analysis", "forest plot subgroups", "stratified analysis"

**Template Features to Look For**:
- Hierarchical forest plot structure
- Grouped studies with subheadings
- Multiple summary diamonds

---

### 6. Sensitivity Analysis Display
**Purpose**: Show robustness of results to various analytical decisions

**Key Elements**:
- Multiple effect estimates under different scenarios
- Comparison of fixed vs random effects
- Leave-one-out analysis results
- Alternative inclusion criteria results

**BioRender Search Terms**: "sensitivity analysis", "robustness plot", "leave-one-out"

**Template Features to Look For**:
- Comparative forest plot format
- Multiple scenario labels
- Overlapping confidence intervals display

---

### 7. Network Meta-Analysis Diagram (if applicable)
**Purpose**: Show indirect and mixed comparisons across multiple interventions

**Key Elements**:
- Nodes representing interventions
- Edges representing direct comparisons
- Edge thickness proportional to number of studies
- Node size proportional to number of participants

**BioRender Search Terms**: "network meta-analysis", "network diagram", "indirect comparison", "treatment network"

**Template Features to Look For**:
- Network graph layout
- Weighted nodes and edges
- Clear intervention labels

---

## How to Generate These Mockups in BioRender

### Step 1: Install and Configure BioRender
```bash
# In Claude Code:
/plugin install biorender@life-sciences
/plugin  # Then select "Manage plugins" → "biorender" → "Configure"
# Enter your BioRender credentials
# Restart Claude Code
```

### Step 2: Search for Templates
Once BioRender is configured, you can ask Claude to:
- Search for templates using the search terms above
- Browse available graphical elements
- Access pre-made meta-analysis templates

### Step 3: Generate Mockups
Request Claude to:
- Create new figures from templates
- Customize with your study data
- Export in various formats (PNG, SVG, PDF)

---

## Example Workflow

1. **Start with PRISMA**: Create the flow diagram first to establish your study selection narrative
2. **Main Forest Plot**: Generate the primary outcome forest plot
3. **Publication Bias**: Create funnel plot to assess bias
4. **Quality Assessment**: Show risk of bias across studies
5. **Subgroup/Sensitivity**: Add exploratory analyses
6. **Network Diagram**: Only if conducting network meta-analysis

---

## Tips for Meta-Analysis Figures

- **Consistency**: Use the same color scheme across all figures
- **Clarity**: Ensure text is readable at publication size
- **Data Accuracy**: Double-check all numbers match your analysis
- **Guidelines**: Follow PRISMA 2020 statement recommendations
- **Journal Requirements**: Check target journal's figure specifications

---

## Common Color Schemes

**Risk of Bias**:
- Low risk: Green (#4CAF50)
- Unclear risk: Yellow (#FFC107)
- High risk: Red (#F44336)

**Forest Plots**:
- Significant favoring treatment: Blue
- Significant favoring control: Red
- Non-significant: Gray or black

**Network Diagrams**:
- Use distinct colors for different intervention classes
- Keep placebo/control in neutral color (white or gray)
