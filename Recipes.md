# Nvumi Recipes

Below are a few examples of custom conversions/mathematical functions to get you started with your config. These hopefully illustrate the kinds of things you could expand nvumi with and hopefully serve as inspiration.

Some of these have been inspired by the original numi community plugins section on their GitHub so its worth linking/crediting that [here](https://github.com/nikolaeu/numi/tree/master/plugins)!

## Custom Conversions

Custom conversions allow you to define unit conversions beyond those provided by `numi-cli`. You can specify conversion factors and alias phrases for natural language inputs.

### **Speed Units**
```lua
custom_conversions = {
  {
    id = "kmh",
    phrases = "kmh, kmph, khm, kph, klicks, kilometers per hour",
    base_unit = "speed",
    format = "km/h",
    ratio = 1, -- base ratio
  },
  {
    id = "mph",
    phrases = "mph, miles per hour",
    base_unit = "speed",
    format = "mph",
    ratio = 1.609344, -- 1 mph equals 1.609344 km/h
  },
  {
    id = "meterspersecond",
    phrases = "mps, meters per second",
    base_unit = "speed",
    format = "m/s",
    ratio = 0.27778, -- 1 km/h ≈ 0.27778 m/s
  },
  {
    id = "knots",
    phrases = "kts, knots",
    base_unit = "speed",
    format = "kt",
    ratio = 1.852, -- 1 knot = 1.852 km/h
  },
}
```

### **Volume Units**
```lua
custom_conversions = {
  {
    id = "liters",
    phrases = "l, liter, liters",
    base_unit = "volume",
    format = "L",
    ratio = 1,
  },
  {
    id = "gallons",
    phrases = "gal, gallon, gallons",
    base_unit = "volume",
    format = "gal",
    ratio = 3.78541, -- 1 gallon = 3.78541 liters
  },
}
```

### **Electrical Units**
```lua
custom_conversions = {
  {
    id = "watt",
    phrases = "watt, W",
    format = "W",
    ratio = 1,
  },
  {
    id = "kilowatt",
    phrases = "kilowatt, kW",
    base_unit = "watt",
    format = "kW",
    ratio = 1000,
  },
  {
    id = "megawatt",
    phrases = "megawatt, MW",
    base_unit = "watt",
    format = "MW",
    ratio = 1000000,
  },
}
```

## Custom Functions

Custom functions extend the mathematical capabilities of nvumi, allowing user-defined calculations.

### **Factorial**
```lua
custom_functions = {
  {
    def = { phrases = "factorial, fact" },
    fn = function(args)
      local function factorial(n)
        if n > 100 then return math.huge end -- avoid crashing nvim!!
        if n <= 1 then return 1 end
        return n * factorial(n - 1)
      end
      return { double = factorial(math.floor(args[1].double)) }
    end,
  },
}
```

### **Logarithm (Base 2 & Custom Base)**
```lua
custom_functions = {
  {
    def = { id = "log", phrases = "log" },
    fn = function(values)
      local function getBaseLog(x, y)
        local res = math.log(y) / math.log(x)
        return res ~= math.huge and res or 1
      end
      if #values == 1 then
        return { double = getBaseLog(2, values[1].double) }
      elseif #values == 2 then
        return { double = getBaseLog(values[1].double, values[2].double) }
      end
      return { double = values[1].double }
    end,
  },
}
```

### **Tax calculator**
```lua
custom_functions = {
  {
    def = { id = "vat", phrases = "vat, tax, nett" },
    fn = function(values)
      local vat = values[2] and values[2].double or 20 -- default 20% VAT
      return { double = (values[1].double / (vat + 100)) * 100 }
    end,
  },
}
```

### **Min & Max Functions**
```lua
custom_functions = {
  {
    def = { id = "nmin", phrases = "nmin" },
    fn = function(values)
      local min_val = math.min(table.unpack(vim.tbl_map(function(v) return v.double end, values)))
      return { double = min_val }
    end,
  },
  {
    def = { id = "nmax", phrases = "nmax" },
    fn = function(values)
      local max_val = math.max(table.unpack(vim.tbl_map(function(v) return v.double end, values)))
      return { double = max_val }
    end,
  },
}
```

### **Standard Deviation**
```lua
custom_functions = {
  {
    def = { id = "stddev", phrases = "stddev, sd" },
    fn = function(values)
      local function sum(arr)
        local total = 0
        for _, v in ipairs(arr) do
          total = total + v.double
        end
        return total
      end

      local function average(arr)
        return sum(arr) / #arr
      end

      local function squared_dist(a, b)
        return (a - b) ^ 2
      end

      local function variance(arr)
        local mean = average(arr)
        local total_var = 0
        for _, v in ipairs(arr) do
          total_var = total_var + squared_dist(v.double, mean)
        end
        return total_var / #arr
      end

      return { double = math.sqrt(variance(values)) }
    end,
  },
}
```

### **Percentage Change**
```lua
custom_functions = {
  {
    def = { id = "pc", phrases = "pc" },
    fn = function(values)
      if #values ~= 2 then return nil end
      local initial, final = values[1].double, values[2].double
      if initial == 0 then return nil end
      return { double = ((final - initial) / initial) * 100 }
    end,
  },
}
```

This page will be updated as more useful functions and conversions are added!

