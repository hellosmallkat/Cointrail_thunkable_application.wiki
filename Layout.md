## Overview
This page is designed to show the layout of the app from the frontend to the backend and the interactions in between. 

1. [Full Stack Diagram](#flow-chart)
2. [Database](#database)

# Flow chart
A full-stack diagram showing interactions among front end, backend, cloud functions and the web API that the app uses

<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/a12254d0-cb4e-4932-b58d-8fe11ff7a2e6" height=700 width=1300>


# Database

## User Data
Database schema for user data:
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "authId": {
      "type": "string"
    },
    "birthday": {
      "type": "string"
    },
    "budget": {
      "type": "number"
    },
    "categories": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "categoryTotals": {
      "type": "array",
      "items": {
        "type": "number"
      }
    },
    "expenses": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "amount": {
            "type": "string"
          },
          "date": {
            "type": "string",
            "format": "date-time"
          },
          "store": {
            "type": "string"
          }
        },
        "required": ["amount", "date", "store"]
      }
    },
    "gender": {
      "type": "string"
    },
    "imageURL": {
      "type": "string"
    },
    "name": {
      "type": "string"
    },
    "recurringExpenses": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "amount": {
            "type": "string"
          },
          "category": {
            "type": "string"
          },
          "date": {
            "type": "string",
            "format": "date-time"
          },
          "store": {
            "type": "string"
          }
        },
        "required": ["amount", "category", "date", "store"]
      }
    }
  },
  "required": ["authId", "birthday", "budget", "categories", "categoryTotals", "expenses", "gender", "imageURL", "name", "recurringExpenses"]
}

```

## Metrics

Backend schema for metrics gathered:
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "Adoption": {
      "type": "object",
      "properties": {
        "Daily active Users": {
          "type": "string"
        },
        "Monthly Users": {
          "type": "string"
        },
        "Total number of users": {
          "type": "string"
        }
      },
      "required": ["Daily active Users", "Monthly Users", "Total number of users"]
    },
    "CTR": {
      "type": "object",
      "properties": {
        "usersCompletedGoldenPath": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "required": ["usersCompletedGoldenPath"]
    },
    "NPS": {
      "type": "object",
      "properties": {
        "ratings": {
          "type": "array",
          "items": {
            "type": "number"
          }
        }
      },
      "required": ["ratings"]
    }
  },
  "required": ["Adoption", "CTR", "NPS"]
}

```

## Mail

Backend Schema for welcome mail:
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "mail": {
      "type": "object",
      "properties": {
        "user": {
          "type": "string"
        },
        "delivery": {
          "type": "object",
          "properties": {
            "attempts": {
              "type": "integer"
            },
            "endTime": {
              "type": "string",
              "format": "date-time"
            },
            "error": {
              "type": "null"
            },
            "info": {
              "type": "object",
              "properties": {
                "accepted": {
                  "type": "array",
                  "items": {
                    "type": "string",
                    "format": "email"
                  }
                },
                "messageId": {
                  "type": "string"
                },
                "pending": {
                  "type": "array",
                  "items": {}
                },
                "rejected": {
                  "type": "array",
                  "items": {}
                },
                "response": {
                  "type": "string"
                },
                "leaseExpireTime": {
                  "type": "null"
                },
                "startTime": {
                  "type": "string",
                  "format": "date-time"
                },
                "state": {
                  "type": "string",
                  "enum": ["SUCCESS", "FAILURE", "PENDING"]
                }
              },
              "required": ["accepted", "messageId", "response", "startTime", "state"]
            },
            "message": {
              "type": "object",
              "properties": {
                "html": {
                  "type": "string"
                },
                "subject": {
                  "type": "string"
                },
                "text": {
                  "type": "string"
                },
                "to": {
                  "type": "array",
                  "items": {
                    "type": "string",
                    "format": "email"
                  }
                }
              },
              "required": ["html", "subject", "text", "to"]
            }
          },
          "required": ["attempts", "endTime", "info", "message"]
        }
      },
      "required": ["user", "delivery"]
    }
  }
}
```
