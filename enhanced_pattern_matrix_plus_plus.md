# PMatrix++ for kNN Forecasting README

An advanced pattern recognition indicator that leverages k-Nearest Neighbors (kNN) machine learning to forecast price movements by analysing historical price patterns. This enhanced version extends the original Pattern Matrix with volume integration, pattern success tracking, dynamic time horizons, and improved distance metrics to deliver more accurate and adaptive predictions.

Unlike static pattern recognition tools, PMatrix++ continuously learns from historical patterns and adapts its predictions based on their success rates, providing a sophisticated framework for identifying similar market conditions and forecasting potential price movements.

## Key Features

### 🧠 Enhanced kNN Pattern Matching

The indicator constructs multi-dimensional patterns using price action components (body, range, wicks) and optional volume data. These patterns are stored in a dynamic dictionary and matched against current market conditions using sophisticated distance calculations that consider both shape similarity and magnitude differences.

### 📊 Volume Integration

Pattern analysis can incorporate volume profiles and volume delta patterns alongside traditional price patterns. Volume normalisation ensures consistent comparison across different market periods, whilst directional volume patterns capture the relationship between volume and price movement.

### 📈 Pattern Success Tracking

The system maintains a success rate for each stored pattern based on historical prediction accuracy. Patterns with higher success rates receive greater weight in future predictions, creating a self-improving system that learns from past performance.

### ⏱️ Dynamic Time Horizon

Prediction horizons automatically adjust based on current market volatility. High volatility periods use shorter prediction windows, whilst low volatility periods extend the forecast horizon, optimising prediction accuracy across different market regimes.

### 🎯 Improved Distance Metrics

Advanced correlation-based distance calculations capture pattern shape similarity more effectively than simple Euclidean distance. The system considers correlation, magnitude differences, and volatility patterns to identify truly similar market conditions.

## How It Works

### Pattern Construction

The indicator constructs patterns from the last N bars using:
- **Body patterns**: Open-to-close movements normalised by ATR
- **Range patterns**: High-to-low ranges relative to volatility
- **Wick patterns**: Upper and lower wick sizes
- **Volume profiles**: Normalised volume relative to moving average (optional)
- **Volume delta**: Directional volume weighted by price movement (optional)

### Pattern Matching Process

Current patterns are compared against historical patterns using sophisticated distance metrics that evaluate:
- **Shape correlation**: How similar the pattern shapes are
- **Magnitude differences**: How close the pattern sizes are
- **Volatility similarity**: How comparable the pattern volatilities are

### Success-Based Weighting

Each pattern's influence on predictions is weighted by:
- **Distance similarity**: Closer patterns have more influence
- **Historical success rate**: Patterns with better track records are weighted higher
- **Usage frequency**: Patterns must be used a minimum number of times before success weighting applies

### Adaptive Forecasting

The system dynamically adjusts based on:
- **Market volatility**: Shorter horizons in volatile markets, longer in stable conditions
- **Pattern confidence**: Higher confidence when multiple similar patterns agree
- **Success rates**: Visual feedback through line transparency based on pattern reliability

## Parameters Explained

### 📊 General Settings

Configure the core pattern recognition parameters including pattern length (number of bars), dictionary size (patterns stored), and prediction horizon. The smoothing lookback controls how much the prediction target is filtered.

### 🔧 Enhancement Features

Toggle advanced features including volume integration, pattern success tracking, dynamic time horizons, and improved distance metrics. Each enhancement can be enabled independently to suit different trading styles.

### 🧠 kNN Controls

Set the number of nearest neighbours to consider, ATR multiplier for bands, and prediction smoothing. The weighting method determines how neighbour influences are calculated.

### 📈 Success Tracking

Control how pattern success rates decay over time and the minimum usage threshold before success weighting applies. Higher decay factors preserve historical performance longer.

### 📊 Volume Integration

Configure volume normalisation periods and the weight of volume patterns in distance calculations. Volume patterns complement price patterns without overwhelming them.

### 🎨 Visual Enhancements

Customise colours and enable pattern visualisation. The indicator displays the most similar historical pattern as boxes and lines, with transparency indicating confidence levels.

## Use Cases

### Swing Trading

Pattern similarity analysis helps identify potential turning points by comparing current conditions to historical reversals. Success tracking ensures focus on patterns with proven reliability.

### Trend Following

Dynamic time horizons adapt to market volatility, providing shorter signals in trending markets and longer-term guidance in ranging conditions.

### Volume Analysis

Volume integration reveals patterns invisible to price-only analysis, particularly useful for identifying institutional activity and market participation changes.

### Risk Management

Confidence levels and success rates provide quantitative measures of prediction reliability, helping size positions appropriately based on pattern quality.

## Customisation Tips

**High Volatility Markets**: Enable dynamic horizons and increase smoothing to reduce noise whilst maintaining responsiveness.

**Low Volume Markets**: Disable volume integration to focus purely on price patterns, or reduce volume weighting significantly.

**Pattern Quality**: Increase minimum pattern uses and enable success tracking to focus on historically reliable patterns.

**Visual Clarity**: Adjust ATR multipliers and smoothing to balance sensitivity with stability based on timeframe and instrument characteristics.

## Technical Implementation

The indicator employs several advanced techniques:
- **Matrix operations** for efficient pattern storage and comparison
- **Correlation calculations** for improved similarity matching  
- **Exponential decay** for pattern success rate management
- **Dynamic arrays** for efficient memory management
- **Normalisation techniques** for cross-timeframe consistency

## Final Thoughts

PMatrix++ represents a sophisticated approach to pattern recognition that combines traditional technical analysis with machine learning principles. By incorporating volume analysis, success tracking, and adaptive horizons, it provides a comprehensive framework for identifying high-probability trading opportunities based on historical precedent rather than predictive speculation.