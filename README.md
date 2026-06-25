[Hm Product Review](https://apify.com/pintostudio/hm-product-review?fpr=data)

# H&M Product Review Actor Documentation

## Overview

This Apify actor gets product review from h&m website, one of the world's largest retail digital platforms. It enables developers, and researchers to programmatically access to H&M's extensive products database through a simple API interface.

## Features

- Get h&m product review
- Easy integration with other applications and workflows
- Efficient data extraction with rate limiting and error handling

## Input Parameters

- `sku` (required): Sku of the product

## Usage Examples

### Basic Usage

```
const input = {
    "sku": "1258254001002"
   

   
};
```

## Output Format

The actor returns data in JSON format with the following structure:

```
[
  {
    "sku": "1258254001002",
    "questions": 0,
    "relatedQuestions": 0,
    "comments": 0,
    "answers": 0,
    "relatedAnswers": 0,
    "reviews": 0,
    "averageRating": null,
    "ratingBreakdown": {
      "1": 0,
      "2": 0,
      "3": 0,
      "4": 0,
      "5": 0
    },
    "dimensions": [
      {
        "id": 1,
        "sortOrder": 1,
        "label": "True to Size",
        "type": 2,
        "required": false,
        "average": null,
        "values": [
          {
            "id": 1,
            "sortOrder": 0,
            "label": "Runs Small"
          },
          {
            "id": 2,
            "sortOrder": 1,
            "label": "True to Size"
          },
          {
            "id": 3,
            "sortOrder": 2,
            "label": "Runs Large"
          }
        ]
      },
      {
        "id": 3,
        "sortOrder": 3,
        "label": "Length",
        "type": 2,
        "required": false,
        "average": null,
        "values": [
          {
            "id": 7,
            "sortOrder": 0,
            "label": "Runs Short"
          },
          {
            "id": 8,
            "sortOrder": 1,
            "label": "True to Size"
          },
          {
            "id": 9,
            "sortOrder": 2,
            "label": "Runs Long"
          }
        ]
      }
    ],
    "ratings": 0,
    "attributes": [
      {
        "type": "ageGroup",
        "typeLabel": "ageGroup",
        "values": [
          {
            "value": "Adult",
            "valueLabel": "Adult"
          }
        ]
      },
      {
        "type": "assortmentType",
        "typeLabel": "assortmentType",
        "values": [
          {
            "value": "Clothing",
            "valueLabel": "Clothing"
          }
        ]
      },
      {
        "type": "color",
        "typeLabel": "color",
        "values": [
          {
            "value": "Beige",
            "valueLabel": "Beige"
          }
        ]
      },
      {
        "type": "colorNames",
        "typeLabel": "colorNames",
        "values": [
          {
            "value": "Light beige",
            "valueLabel": "Light beige"
          }
        ]
      },
      {
        "type": "productGroup",
        "typeLabel": "productGroup",
        "values": [
          {
            "value": "Outerwear",
            "valueLabel": "Outerwear"
          }
        ]
      },
      {
        "type": "productType",
        "typeLabel": "productType",
        "values": [
          {
            "value": "Jacket",
            "valueLabel": "Jacket"
          }
        ]
      },
      {
        "type": "size",
        "typeLabel": "size",
        "values": [
          {
            "value": "XS",
            "valueLabel": "XS"
          }
        ]
      }
    ],
    "userSettings": {
      "shopperProfiles": [
        {
          "name": "Body Type",
          "label": "Body Type",
          "type": 0,
          "hidden": false,
          "required": false,
          "collectDuringContentSubmit": true,
          "displayPublic": true,
          "values": [
            {
              "id": 1,
              "label": "Slim",
              "hidden": false,
              "sortOrder": 0
            },
            {
              "id": 2,
              "label": "Athletic",
              "hidden": false,
              "sortOrder": 1
            },
            {
              "id": 3,
              "label": "Average",
              "hidden": false,
              "sortOrder": 2
            },
            {
              "id": 4,
              "label": "Broad",
              "hidden": false,
              "sortOrder": 3
            },
            {
              "id": 5,
              "label": "Plus Size",
              "hidden": false,
              "sortOrder": 4
            }
          ]
        },
        {
          "name": "Height",
          "label": "Height",
          "type": 0,
          "hidden": false,
          "required": false,
          "collectDuringContentSubmit": true,
          "displayPublic": true,
          "values": [
            {
              "id": 12,
              "label": "< 5'1",
              "hidden": false,
              "sortOrder": 0
            },
            {
              "id": 13,
              "label": "5'1 - 5'3",
              "hidden": false,
              "sortOrder": 1
            },
            {
              "id": 14,
              "label": "5'3 - 5'5",
              "hidden": false,
              "sortOrder": 2
            },
            {
              "id": 15,
              "label": "5'5 - 5'7",
              "hidden": false,
              "sortOrder": 3
            },
            {
              "id": 16,
              "label": "5'7 - 5'9",
              "hidden": false,
              "sortOrder": 4
            },
            {
              "id": 17,
              "label": "5'9 -  5'11",
              "hidden": false,
              "sortOrder": 5
            },
            {
              "id": 18,
              "label": "5'11 - 6'1",
              "hidden": false,
              "sortOrder": 6
            },
            {
              "id": 19,
              "label": "6'1  - 6'3",
              "hidden": false,
              "sortOrder": 7
            },
            {
              "id": 20,
              "label": "6'3 - 6'5",
              "hidden": false,
              "sortOrder": 8
            },
            {
              "id": 21,
              "label": "6'5 - 6'7",
              "hidden": false,
              "sortOrder": 9
            },
            {
              "id": 22,
              "label": "> 6'7",
              "hidden": false,
              "sortOrder": 10
            }
          ]
        }
      ]
    }
  }
]
```

## Best Practices

- Use specific search terms for better results
- Implement pagination for large data sets
- Consider rate limiting for bulk requests
- Cache results when appropriate
- Handle error responses gracefully

## Error Handling

The actor implements robust error handling for common scenarios:

- Invalid input parameters
- Network connectivity issues
- Rate limiting responses
- Invalid or empty search results

## Limitations

- Maximum 100 results per page
- Rate limiting applies to prevent server overload
- Some premium recipes might not be accessible
- Search results depend on Tasty.co's content availability

## Support

For issues and feature requests, please:
Contact support at [pintoflowpt@gmail.com](mailto:pintoflowpt@gmail.com)

## Related Projects

- [https://apify.com/pintostudio/hm-product-search](https://apify.com/pintostudio/hm-product-search)
- [https://apify.com/pintostudio/hm-product-description](https://apify.com/pintostudio/hm-product-description)
- [https://apify.com/pintostudio/hm-similar-product](https://apify.com/pintostudio/hm-similar-product)

## About H&M

### Company Overview

Hennes & Mauritz AB (H&M) is a multinational clothing retail company headquartered in Stockholm, Sweden. Founded in 1947 by Erling Persson, H&M has grown from a single women's clothing store called "Hennes" in Västerås, Sweden, to one of the world's largest fashion retailers. The company operates in over 75 markets worldwide with more than 4,000 stores and robust online presence.

### Business Model

H&M's business model is based on offering fashion-forward clothing at competitive prices through:

- Fast-fashion production and distribution
- In-house design team creating collections
- Sustainable fashion initiatives
- Multi-brand portfolio strategy
- Integrated digital and physical retail experience

### Brand Portfolio

- H&M: Main brand offering fashion for men, women, teenagers, and children
- COS: Higher-end minimalist fashion
- Weekday: Street fashion with a social awareness focus
- Monki: Colorful and creative youth-oriented fashion
- & Other Stories: Premium accessories and ready-to-wear collections
- ARKET: Modern-day market offering essential products
- H&M HOME: Interior design and decorations

### Sustainability Initiatives

H&M has committed to several sustainability goals:

- Circular fashion economy implementation
- Use of recycled materials
- Garment collecting program
- Conscious collection using sustainable materials
- Goal to use 100% recycled or sustainably sourced materials by 2030