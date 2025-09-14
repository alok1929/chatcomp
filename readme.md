# AI Model Comparison for Product Recommendations

## Project Overview

This project compares how different AI models (OpenAI GPT, Claude, Gemini, and Perplexity) make product recommendations when given similar prompts. The goal is to understand:

1. **Inject 10 different prompts** about the same product category (earbuds under $100)
2. **Figure out why models chose particular products** - analyze decision-making patterns
3. **Identify which products came last consistently** across different models

## What I'm Trying to Do

### 🎯 Core Objectives
- **Multi-Model Testing**: Query 4 different AI models with varied prompts about the same product category
- **Decision Pattern Analysis**: Understand the reasoning behind each model's recommendations
- **Consistency Analysis**: Identify which products are consistently ranked lower across models
- **Bias Detection**: Discover if certain models favor specific brands or features

### 🔍 Current Focus: Wireless Earbuds Under $100
The project currently focuses on wireless earbuds under $100 as a test case, using prompts with different contexts:
- Budget-focused prompts
- Sound quality-focused prompts  
- Workout/fitness-focused prompts
- General value prompts

## Project Structure

```
/chatcomp/
├── rough.ipynb          # Main experimental notebook
├── responses.csv        # Collected model responses and recommendations
├── secrets/
│   └── secrets.ini     # API keys for different models
├── readme.md           # This file
└── a.json             # Analysis results storage
```

## Models Being Tested

1. **OpenAI GPT-4o Mini** - Latest OpenAI model
2. **Claude Sonnet 4** - Anthropic's reasoning-focused model  
3. **Google Gemini 2.5 Flash** - Google's multimodal model
4. **Perplexity Sonar Pro** - Search-augmented AI model

## Current Results

### Sample Model Responses (Budget Context):
- **OpenAI**: SoundPEATS True Wireless Earbuds - *Excellent sound quality, connectivity, affordable price*
- **Claude**: Anker Soundcore Liberty 3 Pro - *Excellent sound with customizable EQ, good ANC*
- **Gemini**: Soundcore Space A40 - *Best ANC under $100, multipoint connectivity*
- **Perplexity**: EarFun Air Pro 4 - *Superior sound, ANC, value for under $100*

## Key Features

### 🤖 Multi-Model Querying
- Concurrent API calls to all 4 models
- Consistent prompt formatting across models
- Response collection and storage

### 📊 Analysis Functions
- `analyze_model_decision_patterns()` - Identifies decision-making heuristics
- `extract_product_rankings()` - Extracts and ranks mentioned products
- Pattern detection for brand preferences and feature priorities

### 💾 Data Storage
- CSV format for easy analysis (`responses.csv`)
- JSON format for structured analysis results
- Timestamp tracking for response comparison

## Setup Instructions

1. **Install Dependencies**:
   ```bash
   pip install openai google-generativeai anthropic aiohttp pandas
   ```

2. **Configure API Keys**:
   Create `secrets/secrets.ini` with:
   ```ini
   [secrets]
   openai_api_key = your_openai_key
   anthropic_api_key = your_anthropic_key  
   gemini_api_key = your_gemini_key
   perplexity_api_key = your_perplexity_key
   ```

3. **Run the Analysis**:
   Open `rough.ipynb` and execute the cells to run multi-model queries and analysis.

## Analysis Goals

### 🧠 Decision Pattern Analysis
- **Feature Prioritization**: Which features each model emphasizes (ANC, battery, sound quality)
- **Brand Preferences**: Whether models show bias toward certain brands
- **Price Sensitivity**: How models interpret "under $100" constraint
- **Reasoning Depth**: Comparison of explanation quality across models

### 📈 Ranking Consistency  
- **Top Performers**: Products consistently recommended by multiple models
- **Bottom Performers**: Products that consistently rank last or aren't mentioned
- **Model Divergence**: Areas where models disagree significantly

### 🎯 Use Cases
This framework can be extended to analyze:
- Consumer electronics recommendations
- Software tool comparisons  
- Service provider recommendations
- Any domain where multiple AI models might provide different advice

## Next Steps

- [ ] Expand to 10+ different prompt variations
- [ ] Implement statistical analysis of ranking consistency
- [ ] Add visualization of model agreement/disagreement patterns
- [ ] Test with additional product categories
- [ ] Build automated bias detection algorithms

## Files Explained

- **`rough.ipynb`**: Main experimental notebook with model querying and analysis code
- **`responses.csv`**: Stores all model responses in structured format for analysis
- **`secrets/secrets.ini`**: Contains API keys for all models (not in git)
- **`a.json`**: Stores structured analysis results and patterns

---

*This project helps understand how different AI models approach product recommendations and reveals potential biases or patterns in their decision-making processes.*


## Project Status 🚧

**I'm not there yet - this project is still in development and needs help!**

This is an experimental framework for analyzing how different AI models approach product recommendations. While the core concept is solid, there are several areas where I could use assistance:

### What's Working
- ✅ Basic API integration with OpenAI, Claude, Gemini, and Perplexity
- ✅ Simple data collection and CSV storage
- ✅ Initial prompt testing framework

### What Needs Work
- ❓ **Statistical Analysis**: Need better methods for quantifying model agreement/disagreement
- ❓ **Visualization**: Could use charts and graphs to show recommendation patterns
- ❓ **Bias Detection**: Need algorithms to identify systematic biases in recommendations
- ❓ **Prompt Engineering**: Could use more sophisticated prompt variations
- ❓ **Data Processing**: Better parsing and structuring of model responses
- ❓ **Documentation**: More detailed setup instructions and troubleshooting

### Areas Where I Need Help
1. **Data Science Expertise**: Statistical analysis of ranking consistency
2. **Visualization**: Creating meaningful charts and dashboards
3. **ML/AI**: Building bias detection algorithms
4. **Code Quality**: Better error handling and code organization
5. **Documentation**: Clearer instructions and examples

### Contributing
If you're interested in helping improve this analysis framework, I'd welcome contributions in any of the areas above. This is a learning project and collaboration would be valuable!

