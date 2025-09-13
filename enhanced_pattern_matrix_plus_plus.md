# PMatrix++ for kNN Forecasting README

An advanced pattern recognition indicator that leverages k-Nearest Neighbours (kNN) machine learning to forecast price movements by analysing historical price patterns. This enhanced version extends the original Pattern Matrix with volume integration, pattern success tracking, dynamic time horizons, and improved distance metrics to deliver more accurate and adaptive predictions.

Unlike static pattern recognition tools, PMatrix++ continuously learns from historical patterns and adapts its predictions based on their success rates, providing a sophisticated framework for identifying similar market conditions and forecasting potential price movements.

![screenshot](enhanced_pattern_matrix_plus_plus_screenshot.png)

In the above screenshot you can see:
1. Dashed green bars indicating the predictive candle movements and an average direction indicator.
2. Purple boxes that show the previous predictions - these give you an idea of how accurate it is with your given settings as the price action plays out.

I've found this to be a surprisingly accurate when used with a large enough dictionary size (historical price data) in the 30m, 1h, 4h timeframes. It should be noted that this does not take news events, sentiment or other social dynamics into account and should only be used as one indicator in your toolbox.

## Disclaimer

This indicator is provided for educational purposes only and should not be considered financial advice. Trading involves significant risk, and it is possible to lose more than your initial investment. Always conduct your own research and consider consulting with a financial adviser before making trading decisions. The author is not responsible for any losses incurred through the use of this indicator or any related strategies.

## Usage

- Copy into a new script in TradingView's Pine Script editor.
- Adjust the parameters to suit your trading style and the specific market conditions (you can do this on the charge in the indicator settings).

Note: When the script loads it will take 20-45 seconds to initialise as it builds the pattern dictionary. This is normal, it is chonky.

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

### 📈 Historical Prediction Tracking

The indicator maintains a visual record of past predictions on the chart as semi-transparent boxes. This allows traders to evaluate prediction accuracy over time and assess the indicator's performance in different market conditions.

### 🎨 Pattern Visualisation

When a prediction is made, the most similar historical pattern is displayed as a series of boxes and directional lines. Pattern success rates and usage counts are shown in the display, providing immediate feedback on pattern reliability.

### 🎚️ Regime Bands

Dynamic support and resistance levels are calculated based on prediction bands with ATR multipliers. The bands include upper, middle, and lower levels with colour-coded fill areas to indicate bullish and bearish regimes.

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
- **Historical tracking**: Past predictions remain visible as boxes for performance evaluation

## Parameters Explained

### 📊 General Settings

Configure the core pattern recognition parameters including pattern length (number of bars), dictionary size (patterns stored), and prediction horizon. The smoothing lookback controls how much the prediction target is filtered.

### 📊 Historical Predictions Settings

Configure the maximum number of historical predictions to display, their visual appearance including colour and fill options, and the height multiplier for prediction boxes relative to ATR.

### 🧠 kNN Controls

Set the number of nearest neighbours to consider, ATR multiplier for bands, and prediction smoothing. The weighting method determines how neighbour influences are calculated.

### 📈 Success Tracking

Control how pattern success rates decay over time and the minimum usage threshold before success weighting applies. Higher decay factors preserve historical performance longer.

### 📊 Volume Integration

Configure volume normalisation periods and the weight of volume patterns in distance calculations. Volume patterns complement price patterns without overwhelming them.

### 🎨 Visual Enhancements

Customise colours for positive and negative predictions. The indicator displays the most similar historical pattern as boxes and directional arrows, with pattern success rates and usage counts shown in the visualisation.

### 📏 Additional Settings

Configure the lookback period for regime band calculations, which determines the number of bars used to establish dynamic support and resistance levels.

## Use Cases

### Swing Trading

Pattern similarity analysis helps identify potential turning points by comparing current conditions to historical reversals. Success tracking ensures focus on patterns with proven reliability.

### Trend Following

Dynamic time horizons adapt to market volatility, providing shorter signals in trending markets and longer-term guidance in ranging conditions.

### Volume Analysis

Volume integration reveals patterns invisible to price-only analysis, particularly useful for identifying institutional activity and market participation changes.

### Risk Management

Confidence levels and success rates provide quantitative measures of prediction reliability, helping size positions appropriately based on pattern quality. Historical prediction tracking allows backtesting of indicator performance.

### Pattern Analysis

Visual pattern matching displays help identify recurring market structures and assess which patterns perform best in current market conditions.

## Customisation Tips

**High Volatility Markets**: Enable dynamic horizons and increase smoothing to reduce noise whilst maintaining responsiveness.

**Low Volume Markets**: Disable volume integration to focus purely on price patterns, or reduce volume weighting significantly.

**Pattern Quality**: Increase minimum pattern uses and enable success tracking to focus on historically reliable patterns.

**Visual Clarity**: Adjust ATR multipliers and smoothing to balance sensitivity with stability based on timeframe and instrument characteristics. Configure historical prediction limits to avoid chart clutter whilst maintaining useful historical context.

## Technical Implementation

The indicator employs several advanced techniques:
- **Matrix operations** for efficient pattern storage and comparison
- **Correlation calculations** for improved similarity matching
- **Exponential decay** for pattern success rate management
- **Dynamic arrays** for efficient memory management
- **Normalisation techniques** for cross-timeframe consistency
- **Box rendering** for historical prediction and pattern visualisation
- **Conditional execution** to optimise performance with bar state checks

## Credits

- Forked from https://www.tradingview.com/script/ayYqzK8u-AiTrend-Pattern-Matrix-for-kNN-Forecasting-AiBitcoinTrend/ , Enhanced with Volume Integration, Pattern Success Tracking, Dynamic Time Horizon, Historical Prediction Tracking, Improved Distance Metrics and more.
