# Category Inference

How to determine product categories from Wiser data when structured hierarchy is or isn't available.

## When Structured Hierarchy Exists

### Row-Based 360 (Best Buy Canada-style)

Use the Department field directly. Parse the hierarchical format:

```python
# Department format: "102/44/Ink/Toner Consumable"
df['DeptCode'] = df['Department'].str.split('/').str[0]
df['SubDeptCode'] = df['Department'].str.split('/').str[1]
df['DeptName'] = df['Department'].str.split('/', n=2).str[2]

# Also available: Class, Subclass, Brand
# Use Department for broad analysis, Class/Subclass for granular
```

### Amazon-Focused 360 (Home Hardware-style)

Two hierarchy systems available — use the internal one (RMS) for consistency with the customer's own reporting:

```python
# RMS hierarchy: 4 levels deep
# "119 - TOOLS, HAND" → code=119, name="TOOLS, HAND"
df['RMS_DeptCode'] = df['RMS Dept Name'].str.split(' - ').str[0].str.strip()
df['RMS_DeptLabel'] = df['RMS Dept Name'].str.split(' - ', n=1).str[1].str.strip()

# Same pattern for Category, Product Class, FLC
# Use RMS Dept Name for broad analysis, FLC for granular

# External hierarchy also available:
# Category Level 1 (broad), Category Level 2 (sub)
```

## When No Hierarchy Exists (Standard 360, NBB, Revionics)

Infer category from product descriptions using keyword matching.

### Keyword-Based Classification

Build a category mapping dictionary. Start broad, refine as needed:

```python
CATEGORY_KEYWORDS = {
    # Sporting Goods (Academy Sports)
    'Firearms & Ammunition': ['rifle', 'pistol', 'shotgun', 'ammunition', 'ammo', 'caliber', '.22',
                              '.223', '.270', '.308', '9mm', 'handgun', 'holster', 'magazine'],
    'Hunting': ['hunting', 'deer', 'duck', 'camo', 'camouflage', 'blind', 'decoy', 'game call',
                'trail cam', 'tree stand', 'scope'],
    'Fishing': ['fishing', 'rod', 'reel', 'lure', 'tackle', 'bait', 'line', 'hook',
                'crankbait', 'spinner', 'fly fishing', 'bass', 'crappie'],
    'Camping & Outdoors': ['tent', 'sleeping bag', 'camp', 'lantern', 'cooler', 'yeti',
                           'backpack', 'hiking', 'flashlight', 'fire starter', 'propane'],
    'Fitness': ['treadmill', 'dumbbell', 'weight', 'exercise', 'yoga', 'fitness',
                'resistance band', 'kettlebell', 'bench press', 'elliptical'],
    'Footwear': ['boot', 'shoe', 'sneaker', 'sandal', 'slipper', 'insole', 'sock'],
    'Apparel': ['shirt', 'jacket', 'pant', 'short', 'hoodie', 'vest', 'glove', 'hat', 'cap'],
    'Golf': ['golf', 'driver', 'putter', 'iron', 'wedge', 'tee', 'golf ball', 'golf club'],
    'Cycling': ['bicycle', 'bike', 'cycling', 'helmet', 'tire', 'pedal'],
    'Team Sports': ['basketball', 'football', 'soccer', 'baseball', 'volleyball', 'bat',
                    'glove', 'cleats'],
    'Gun Maintenance': ['bore', 'cleaner', 'lubricant', 'gun oil', 'cleaning kit', 'solvent',
                        'hoppes', 'brush', 'patches'],

    # Farm & Ranch (Tractor Supply-style / NBB)
    'Animal Feed': ['dog food', 'cat food', 'bird seed', 'chow', 'feed', 'hay', 'shavings'],
    'Fencing': ['fence', 'panel', 'wire', 'post', 't-post', 'cattle panel', 'field fence'],
    'Lawn & Garden': ['mower', 'trimmer', 'seed', 'fescue', 'fertilizer', 'herbicide',
                      'glyphosate', 'mulch'],
    'Power Equipment': ['chainsaw', 'chain oil', 'generator', 'compressor', 'pressure washer'],
    'Hardware': ['bolt', 'screw', 'nail', 'wrench', 'socket', 'drill', 'saw'],

    # Electronics (Best Buy-style)
    'Computing': ['laptop', 'desktop', 'monitor', 'keyboard', 'mouse', 'printer', 'toner',
                  'ink', 'cartridge', 'ssd', 'hard drive', 'usb'],
    'TV & Home Theater': ['tv', 'television', 'soundbar', 'speaker', 'receiver', 'projector',
                          'streaming', 'roku', 'fire stick'],
    'Appliances': ['refrigerator', 'dishwasher', 'washer', 'dryer', 'oven', 'range',
                   'microwave', 'freezer', 'ventilation'],
    'Mobile': ['phone', 'case', 'charger', 'iphone', 'samsung', 'galaxy', 'airpods',
               'headphones', 'earbuds'],
    'Smart Home': ['smart home', 'thermostat', 'doorbell', 'camera', 'alexa', 'google home',
                   'hue', 'smart light'],
    'Gaming': ['xbox', 'playstation', 'nintendo', 'switch', 'controller', 'gaming',
               'console', 'video game'],
}

def infer_category(description):
    """Assign category based on keyword matching in product description."""
    desc_lower = description.lower()
    scores = {}
    for category, keywords in CATEGORY_KEYWORDS.items():
        score = sum(1 for kw in keywords if kw in desc_lower)
        if score > 0:
            scores[category] = score
    if scores:
        return max(scores, key=scores.get)
    return 'Uncategorized'
```

### Refinement Strategy

1. Start with the keyword dictionary above
2. Run classification on the dataset
3. Check the "Uncategorized" bucket — look for common words that could form new categories
4. Check classified items — sample a few from each category to verify accuracy
5. Iterate until Uncategorized is < 10% of SKUs

### Brand-Based Fallback

When descriptions are too cryptic (common in NBB data with abbreviated titles like "TSC FINE SHAVINGS"), use brand or title patterns:

```python
# NBB products often have abbreviated internal names
# Use the retailer set as a signal: farm/ranch retailers → farm/ranch products
FARM_RETAILERS = {'RuralKing', 'atwoods', 'Farm And Fleet', 'Family Farm and Home',
                  'Agri Supply', 'bomgaars com', 'Southernstates', 'Theisens'}
```

## Presenting Categories

When reporting category-level results:

1. Sort categories by number of matched products (most to least)
2. Show category count and % of total
3. Flag "Uncategorized" count prominently — it represents analytical blind spots
4. Let the user override or refine categories if needed
