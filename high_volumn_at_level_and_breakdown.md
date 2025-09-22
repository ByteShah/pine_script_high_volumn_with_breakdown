//@version=5
indicator("Volume-Based S/R Trading Signals", overlay=true, max_lines_count=500, max_boxes_count=500)

// =============================================================================
// INPUT SETTINGS
// =============================================================================

// Volume Profile Settings
vpc_length = input.int(100, "Volume Profile Length", minval=20, maxval=500)
vpc_zones = input.int(20, "Volume Profile Zones", minval=10, maxval=50)
volume_threshold = input.float(70.0, "Volume Threshold %", minval=50.0, maxval=95.0)

// Support/Resistance Settings
sr_strength = input.int(3, "S/R Touch Strength", minval=2, maxval=10)
sr_lookback = input.int(50, "S/R Lookback Period", minval=20, maxval=200)
break_confirmation = input.int(2, "Break Confirmation Bars", minval=1, maxval=5)

// Signal Settings
enable_signals = input.bool(true, "Enable Buy/Sell Signals")
signal_sensitivity = input.float(1.5, "Signal Sensitivity", minval=0.5, maxval=3.0)
volume_confirmation = input.bool(true, "Require Volume Confirmation")

// Visual Settings
show_volume_heatmap = input.bool(true, "Show Volume Heatmap")
show_poc = input.bool(true, "Show Point of Control")
show_value_area = input.bool(true, "Show Value Area")

// Color Settings
color_resistance = input.color(color.new(color.red, 20), "Resistance Color")
color_support = input.color(color.new(color.green, 20), "Support Color")
color_poc = input.color(color.new(color.blue, 0), "POC Color")
color_buy_signal = input.color(color.lime, "Buy Signal Color")
color_sell_signal = input.color(color.red, "Sell Signal Color")

// =============================================================================
// VOLUME PROFILE CALCULATIONS
// =============================================================================

// Get highest and lowest prices in lookback period
var float highest_price = na
var float lowest_price = na
var array<float> volume_at_price = array.new<float>()
var array<float> price_levels = array.new<float>()

if barstate.islast or barstate.isconfirmed
    highest_price := ta.highest(high, vpc_length)
    lowest_price := ta.lowest(low, vpc_length)
    
    // Clear previous data
    array.clear(volume_at_price)
    array.clear(price_levels)
    
    // Calculate price step
    price_step = (highest_price - lowest_price) / vpc_zones
    
    // Initialize arrays
    for i = 0 to vpc_zones - 1
        array.push(price_levels, lowest_price + i * price_step)
        array.push(volume_at_price, 0.0)
    
    // Accumulate volume for each price level
    for j = 0 to vpc_length - 1
        bar_high = high[j]
        bar_low = low[j]
        bar_volume = volume[j]
        
        if not na(bar_volume) and bar_volume > 0
            // Distribute volume across touched price levels
            for k = 0 to vpc_zones - 1
                level_price = array.get(price_levels, k)
                level_price_next = k < vpc_zones - 1 ? array.get(price_levels, k + 1) : highest_price
                
                if bar_low <= level_price_next and bar_high >= level_price
                    current_volume = array.get(volume_at_price, k)
                    array.set(volume_at_price, k, current_volume + bar_volume / vpc_zones)

// Find Point of Control (POC) and Value Area
var float poc_price = na
var float value_area_high = na
var float value_area_low = na
var float max_volume = na

if barstate.islast and array.size(volume_at_price) > 0
    max_volume := array.max(volume_at_price)
    poc_index = array.indexof(volume_at_price, max_volume)
    poc_price := poc_index >= 0 ? array.get(price_levels, poc_index) : na
    
    // Calculate Value Area (70% of total volume)
    total_volume = array.sum(volume_at_price)
    target_volume = total_volume * 0.7
    accumulated_volume = 0.0
    
    value_area_high := poc_price
    value_area_low := poc_price
    
    if not na(poc_price) and poc_index >= 0
        // Expand from POC until we reach 70% of volume
        for i = 0 to vpc_zones - 1
            upper_index = poc_index + i
            lower_index = poc_index - i
            
            if upper_index < vpc_zones
                accumulated_volume += array.get(volume_at_price, upper_index)
                value_area_high := array.get(price_levels, upper_index)
            
            if lower_index >= 0 and lower_index != poc_index
                accumulated_volume += array.get(volume_at_price, lower_index)
                value_area_low := array.get(price_levels, lower_index)
            
            if accumulated_volume >= target_volume
                break

// =============================================================================
// SUPPORT AND RESISTANCE DETECTION
// =============================================================================

// Function to detect if price level has been tested multiple times
is_significant_level(price, tolerance_pct = 0.5) =>
    tolerance = price * tolerance_pct / 100
    touch_count = 0
    
    for i = 1 to sr_lookback
        bar_high = high[i]
        bar_low = low[i]
        
        if bar_low <= price + tolerance and bar_high >= price - tolerance
            touch_count += 1
    
    touch_count >= sr_strength

// Detect significant volume levels as support/resistance
var array<float> resistance_levels = array.new<float>()
var array<float> support_levels = array.new<float>()
var array<float> significant_volumes = array.new<float>()

if barstate.islast and array.size(volume_at_price) > 0 and not na(max_volume)
    array.clear(resistance_levels)
    array.clear(support_levels)
    array.clear(significant_volumes)
    
    volume_threshold_value = max_volume * volume_threshold / 100
    
    for i = 0 to array.size(volume_at_price) - 1
        level_volume = array.get(volume_at_price, i)
        level_price = array.get(price_levels, i)
        
        if level_volume >= volume_threshold_value and is_significant_level(level_price)
            array.push(significant_volumes, level_volume)
            
            if level_price > close
                array.push(resistance_levels, level_price)
            else
                array.push(support_levels, level_price)

// =============================================================================
// SIGNAL GENERATION
// =============================================================================

// Volume confirmation
volume_spike = volume > ta.sma(volume, 20) * signal_sensitivity
avg_volume = ta.sma(volume, 20)

// Price action signals
var bool buy_signal = false
var bool sell_signal = false
var float entry_price = na
var float stop_loss = na
var float take_profit = na

// Reset signals
buy_signal := false
sell_signal := false

if enable_signals and array.size(support_levels) > 0 and array.size(resistance_levels) > 0
    
    // Find nearest support and resistance
    nearest_support = close
    nearest_resistance = close
    
    for i = 0 to array.size(support_levels) - 1
        support_level = array.get(support_levels, i)
        if support_level < close and (na(nearest_support) or support_level > nearest_support)
            nearest_support := support_level
    
    for i = 0 to array.size(resistance_levels) - 1
        resistance_level = array.get(resistance_levels, i)
        if resistance_level > close and (na(nearest_resistance) or resistance_level < nearest_resistance)
            nearest_resistance := resistance_level
    
    // Support breakout (Buy Signal)
    if not na(nearest_support)
        support_broken = ta.crossover(close, nearest_support)
        strong_close = close > open
        volume_confirmed = not volume_confirmation or volume_spike
        
        if support_broken and strong_close and volume_confirmed
            buy_signal := true
            entry_price := close
            stop_loss := nearest_support * 0.98  // 2% below broken support
            take_profit := not na(nearest_resistance) ? nearest_resistance * 0.98 : close * 1.05
    
    // Resistance breakdown (Sell Signal)  
    if not na(nearest_resistance)
        resistance_broken = ta.crossunder(close, nearest_resistance)
        weak_close = close < open
        volume_confirmed = not volume_confirmation or volume_spike
        
        if resistance_broken and weak_close and volume_confirmed
            sell_signal := true
            entry_price := close
            stop_loss := nearest_resistance * 1.02  // 2% above broken resistance
            take_profit := not na(nearest_support) ? nearest_support * 1.02 : close * 0.95

// =============================================================================
// VISUALIZATION
// =============================================================================

// Plot POC
plot(show_poc and not na(poc_price) ? poc_price : na, "POC", color_poc, 3)

// Plot Value Area
fill(plot(show_value_area and not na(value_area_high) ? value_area_high : na, "VA High", color.new(color.gray, 80), 1),
     plot(show_value_area and not na(value_area_low) ? value_area_low : na, "VA Low", color.new(color.gray, 80), 1),
     color.new(color.gray, 90), title="Value Area")

// Draw Support and Resistance Lines
if barstate.islast
    // Draw resistance levels
    if array.size(resistance_levels) > 0
        for i = 0 to array.size(resistance_levels) - 1
            resistance_level = array.get(resistance_levels, i)
            line.new(bar_index - sr_lookback, resistance_level, bar_index + 10, resistance_level, 
                     extend=extend.right, color=color_resistance, width=2, style=line.style_dashed)
            
            if show_volume_heatmap
                volume_index = array.indexof(price_levels, resistance_level)
                if volume_index >= 0
                    level_volume = array.get(volume_at_price, volume_index)
                    volume_intensity = math.round(level_volume / max_volume * 100)
                    label.new(bar_index + 5, resistance_level, "R " + str.tostring(volume_intensity) + "%", 
                             color=color_resistance, style=label.style_label_left, size=size.small)
    
    // Draw support levels
    if array.size(support_levels) > 0
        for i = 0 to array.size(support_levels) - 1
            support_level = array.get(support_levels, i)
            line.new(bar_index - sr_lookback, support_level, bar_index + 10, support_level, 
                     extend=extend.right, color=color_support, width=2, style=line.style_dashed)
            
            if show_volume_heatmap
                volume_index = array.indexof(price_levels, support_level)
                if volume_index >= 0
                    level_volume = array.get(volume_at_price, volume_index)
                    volume_intensity = math.round(level_volume / max_volume * 100)
                    label.new(bar_index + 5, support_level, "S " + str.tostring(volume_intensity) + "%", 
                             color=color_support, style=label.style_label_left, size=size.small)

// Plot buy/sell signals
plotshape(buy_signal, "Buy Signal", shape.triangleup, location.belowbar, color_buy_signal, size=size.normal)
plotshape(sell_signal, "Sell Signal", shape.triangledown, location.abovebar, color_sell_signal, size=size.normal)

// =============================================================================
// ALERTS AND INFORMATION
// =============================================================================

// Create alerts
alertcondition(buy_signal, "Buy Signal", "Buy signal triggered - Support level broken upward with volume confirmation")
alertcondition(sell_signal, "Sell Signal", "Sell signal triggered - Resistance level broken downward with volume confirmation")

// Information table
if barstate.islast
    var table info_table = table.new(position.top_right, 2, 7, bgcolor=color.white, border_width=1)
    
    table.cell(info_table, 0, 0, "Volume S/R Signals", text_color=color.black, text_size=size.normal)
    table.cell(info_table, 1, 0, "", text_color=color.black)
    
    table.cell(info_table, 0, 1, "POC Price:", text_color=color.black, text_size=size.small)
    table.cell(info_table, 1, 1, not na(poc_price) ? str.tostring(poc_price, "#.##") : "N/A", text_color=color.blue, text_size=size.small)
    
    table.cell(info_table, 0, 2, "Support Levels:", text_color=color.black, text_size=size.small)
    table.cell(info_table, 1, 2, str.tostring(array.size(support_levels)), text_color=color.green, text_size=size.small)
    
    table.cell(info_table, 0, 3, "Resistance Levels:", text_color=color.black, text_size=size.small)
    table.cell(info_table, 1, 3, str.tostring(array.size(resistance_levels)), text_color=color.red, text_size=size.small)
    
    table.cell(info_table, 0, 4, "Volume Spike:", text_color=color.black, text_size=size.small)
    table.cell(info_table, 1, 4, volume_spike ? "YES" : "NO", text_color=volume_spike ? color.green : color.red, text_size=size.small)
    
    table.cell(info_table, 0, 5, "Last Signal:", text_color=color.black, text_size=size.small)
    last_signal_text = buy_signal ? "BUY" : (sell_signal ? "SELL" : "NONE")
    last_signal_color = buy_signal ? color.green : (sell_signal ? color.red : color.gray)
    table.cell(info_table, 1, 5, last_signal_text, text_color=last_signal_color, text_size=size.small)
    
    if not na(entry_price) and (buy_signal or sell_signal)
        table.cell(info_table, 0, 6, "Entry/SL/TP:", text_color=color.black, text_size=size.small)
        entry_info = str.tostring(entry_price, "#.##") + "/" + str.tostring(stop_loss, "#.##") + "/" + str.tostring(take_profit, "#.##")
        table.cell(info_table, 1, 6, entry_info, text_color=color.black, text_size=size.tiny)