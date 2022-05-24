{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": -6664428851842531716
  },
  "m_Enabled": 1,
  "m_Script": {
    "m_FileID": 0,
    "m_PathID": -8050484027818119323
  },
  "m_Name": "",
  "State": 8,
  "CastOptionGroups": {
    "array": [
      {
        "Active": 1,
        "Name": "Aggro",
        "Conditional": {
          "RootGroup": {
            "LogicGate": 0,
            "SubGroupsIndexes": [],
            "Conditions": [],
            "SharedConditionals": []
          },
          "SubConditionGroups": []
        },
        "CastOptions": [
          {
            "Active": 1,
            "Name": "OnAggro",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 8123313640000471506
            },
            "Probability": 100,
            "AggroFilter": 2,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 1,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 20.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 900.0
            },
            "TieBreaker": {
              "Source": 0,
              "Pick": 0
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 43,
                    "ConditionType": 0,
                    "ConditionTarget": 0,
                    "FloatValue": 0.0,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "79c46224b688aab45a77936ad8c885d0"
                    },
                    "DayTimeSpan": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "TechReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "EntityCategoryValue": {
                      "MainCategory": 0,
                      "UnitCategory": 0,
                      "StructureCategory": 0,
                      "MaterialCategory": 0,
                      "ResourceLevel": 0
                    },
                    "WeaponTypeValue": 0,
                    "MaterialCategoryValue": 0,
                    "ItemCategory": 0
                  }
                ],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          }
        ]
      },
      {
        "Active": 1,
        "Name": "Follow Up",
        "Conditional": {
          "RootGroup": {
            "LogicGate": 0,
            "SubGroupsIndexes": [],
            "Conditions": [],
            "SharedConditionals": []
          },
          "SubConditionGroups": []
        },
        "CastOptions": [
          {
            "Active": 1,
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -2369814442058867028
            },
            "Probability": 1,
            "AggroFilter": 1,
            "AngleRequirement": 0,
            "IgnoreCooldown": 1,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 25.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 0.0
            },
            "TieBreaker": {
              "Source": 0,
              "Pick": 0
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 7,
                    "ConditionType": 0,
                    "ConditionTarget": 1,
                    "FloatValue": 2.0,
                    "BoolValue": 0,
                    "IntValue": 3,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "1683c59f23e7ae841ab95e33cf1c4ed8"
                    },
                    "DayTimeSpan": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "TechReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "EntityCategoryValue": {
                      "MainCategory": 0,
                      "UnitCategory": 0,
                      "StructureCategory": 0,
                      "MaterialCategory": 0,
                      "ResourceLevel": 0
                    },
                    "WeaponTypeValue": 0,
                    "MaterialCategoryValue": 0,
                    "ItemCategory": 0
                  }
                ],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 7335382000505801342
            },
            "Probability": 1,
            "AggroFilter": 1,
            "AngleRequirement": 0,
            "IgnoreCooldown": 1,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 25.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 0.0
            },
            "TieBreaker": {
              "Source": 0,
              "Pick": 0
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 31,
                    "ConditionType": 0,
                    "ConditionTarget": 0,
                    "FloatValue": 2.5,
                    "BoolValue": 0,
                    "IntValue": 3,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "4d57fe1e46d94c94b9c93a384f7223e4"
                    },
                    "DayTimeSpan": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "TechReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "EntityCategoryValue": {
                      "MainCategory": 0,
                      "UnitCategory": 0,
                      "StructureCategory": 0,
                      "MaterialCategory": 0,
                      "ResourceLevel": 0
                    },
                    "WeaponTypeValue": 0,
                    "MaterialCategoryValue": 0,
                    "ItemCategory": 0
                  }
                ],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -4572714323147786743
            },
            "Probability": 1,
            "AggroFilter": 1,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 18.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 2.0
            },
            "TieBreaker": {
              "Source": 0,
              "Pick": 0
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 30,
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 8.0,
                    "BoolValue": 0,
                    "IntValue": 3,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "ce3629d563cd43b49a620c3b87ca5b08"
                    },
                    "DayTimeSpan": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "TechReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "EntityCategoryValue": {
                      "MainCategory": 0,
                      "UnitCategory": 0,
                      "StructureCategory": 0,
                      "MaterialCategory": 0,
                      "ResourceLevel": 0
                    },
                    "WeaponTypeValue": 0,
                    "MaterialCategoryValue": 0,
                    "ItemCategory": 0
                  }
                ],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          }
        ]
      },
      {
        "Active": 1,
        "Name": "Special moves",
        "Conditional": {
          "RootGroup": {
            "LogicGate": 0,
            "SubGroupsIndexes": [],
            "Conditions": [
              {
                "ConditionSource": 30,
                "ConditionType": 2,
                "ConditionTarget": 0,
                "FloatValue": 10.0,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "d7f62166bdea255418f0e03a2caee50e"
                },
                "DayTimeSpan": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "TechReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "EntityCategoryValue": {
                  "MainCategory": 0,
                  "UnitCategory": 0,
                  "StructureCategory": 0,
                  "MaterialCategory": 0,
                  "ResourceLevel": 0
                },
                "WeaponTypeValue": 0,
                "MaterialCategoryValue": 0,
                "ItemCategory": 0
              },
              {
                "ConditionSource": 30,
                "ConditionType": 2,
                "ConditionTarget": 0,
                "FloatValue": 5.0,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "7ddf307776df4ec40a810919769f638c"
                },
                "DayTimeSpan": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "TechReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "EntityCategoryValue": {
                  "MainCategory": 0,
                  "UnitCategory": 0,
                  "StructureCategory": 0,
                  "MaterialCategory": 0,
                  "ResourceLevel": 0
                },
                "WeaponTypeValue": 0,
                "MaterialCategoryValue": 0,
                "ItemCategory": 0
              },
              {
                "ConditionSource": 31,
                "ConditionType": 5,
                "ConditionTarget": 0,
                "FloatValue": 3.0,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "4d57fe1e46d94c94b9c93a384f7223e4"
                },
                "DayTimeSpan": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "TechReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "EntityCategoryValue": {
                  "MainCategory": 0,
                  "UnitCategory": 0,
                  "StructureCategory": 0,
                  "MaterialCategory": 0,
                  "ResourceLevel": 0
                },
                "WeaponTypeValue": 0,
                "MaterialCategoryValue": 0,
                "ItemCategory": 0
              },
              {
                "ConditionSource": 30,
                "ConditionType": 2,
                "ConditionTarget": 0,
                "FloatValue": 15.0,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "ce3629d563cd43b49a620c3b87ca5b08"
                },
                "DayTimeSpan": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "TechReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "EntityCategoryValue": {
                  "MainCategory": 0,
                  "UnitCategory": 0,
                  "StructureCategory": 0,
                  "MaterialCategory": 0,
                  "ResourceLevel": 0
                },
                "WeaponTypeValue": 0,
                "MaterialCategoryValue": 0,
                "ItemCategory": 0
              },
              {
                "ConditionSource": 30,
                "ConditionType": 2,
                "ConditionTarget": 0,
                "FloatValue": 1.5,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "fbfaf83befaf7144d976394bb8c36f2a"
                },
                "DayTimeSpan": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "TechReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "EntityCategoryValue": {
                  "MainCategory": 0,
                  "UnitCategory": 0,
                  "StructureCategory": 0,
                  "MaterialCategory": 0,
                  "ResourceLevel": 0
                },
                "WeaponTypeValue": 0,
                "MaterialCategoryValue": 0,
                "ItemCategory": 0
              }
            ],
            "SharedConditionals": []
          },
          "SubConditionGroups": []
        },
        "CastOptions": [
          {
            "Active": 1,
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 7335382000505801342
            },
            "Probability": 5,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 10.0,
              "Max": 20.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 10.0
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 1
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 9040852596183134506
            },
            "Probability": 10,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 12.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 45.0
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 1
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 1,
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 0.95,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "DayTimeSpan": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "TechReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "EntityCategoryValue": {
                      "MainCategory": 0,
                      "UnitCategory": 0,
                      "StructureCategory": 0,
                      "MaterialCategory": 0,
                      "ResourceLevel": 0
                    },
                    "WeaponTypeValue": 0,
                    "MaterialCategoryValue": 0,
                    "ItemCategory": 0
                  }
                ],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 3114584742945782360
            },
            "Probability": 5,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 6.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 18.0
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 0
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 1,
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 0.97,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "DayTimeSpan": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "TechReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "EntityCategoryValue": {
                      "MainCategory": 0,
                      "UnitCategory": 0,
                      "StructureCategory": 0,
                      "MaterialCategory": 0,
                      "ResourceLevel": 0
                    },
                    "WeaponTypeValue": 0,
                    "MaterialCategoryValue": 0,
                    "ItemCategory": 0
                  }
                ],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 3965849059608585002
            },
            "Probability": 5,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 15.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 35.0
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 1
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 1,
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 0.9,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "DayTimeSpan": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "TechReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "EntityCategoryValue": {
                      "MainCategory": 0,
                      "UnitCategory": 0,
                      "StructureCategory": 0,
                      "MaterialCategory": 0,
                      "ResourceLevel": 0
                    },
                    "WeaponTypeValue": 0,
                    "MaterialCategoryValue": 0,
                    "ItemCategory": 0
                  }
                ],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 4720193248317921327
            },
            "Probability": 15,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 5.5
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 20.0
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 1
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 1,
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 0.75,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "d7f62166bdea255418f0e03a2caee50e"
                    },
                    "DayTimeSpan": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "TechReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "EntityCategoryValue": {
                      "MainCategory": 0,
                      "UnitCategory": 0,
                      "StructureCategory": 0,
                      "MaterialCategory": 0,
                      "ResourceLevel": 0
                    },
                    "WeaponTypeValue": 0,
                    "MaterialCategoryValue": 0,
                    "ItemCategory": 0
                  }
                ],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -3262017830530755016
            },
            "Probability": 80,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 15.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 60.0
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 0
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 1,
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 0.5,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "d7f62166bdea255418f0e03a2caee50e"
                    },
                    "DayTimeSpan": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "TechReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "EntityCategoryValue": {
                      "MainCategory": 0,
                      "UnitCategory": 0,
                      "StructureCategory": 0,
                      "MaterialCategory": 0,
                      "ResourceLevel": 0
                    },
                    "WeaponTypeValue": 0,
                    "MaterialCategoryValue": 0,
                    "ItemCategory": 0
                  },
                  {
                    "ConditionSource": 76,
                    "ConditionType": 0,
                    "ConditionTarget": 0,
                    "FloatValue": 0.5,
                    "BoolValue": 0,
                    "IntValue": 4,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "d7f62166bdea255418f0e03a2caee50e"
                    },
                    "DayTimeSpan": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "TechReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "EntityCategoryValue": {
                      "MainCategory": 0,
                      "UnitCategory": 0,
                      "StructureCategory": 0,
                      "MaterialCategory": 0,
                      "ResourceLevel": 0
                    },
                    "WeaponTypeValue": 0,
                    "MaterialCategoryValue": 0,
                    "ItemCategory": 0
                  }
                ],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 116717155030618806
            },
            "Probability": 200,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 15.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 70.0
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 0
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 1,
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 0.25,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "d7f62166bdea255418f0e03a2caee50e"
                    },
                    "DayTimeSpan": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "TechReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": ""
                    },
                    "EntityCategoryValue": {
                      "MainCategory": 0,
                      "UnitCategory": 0,
                      "StructureCategory": 0,
                      "MaterialCategory": 0,
                      "ResourceLevel": 0
                    },
                    "WeaponTypeValue": 0,
                    "MaterialCategoryValue": 0,
                    "ItemCategory": 0
                  }
                ],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          }
        ]
      },
      {
        "Active": 1,
        "Name": "Basic attacks",
        "Conditional": {
          "RootGroup": {
            "LogicGate": 0,
            "SubGroupsIndexes": [],
            "Conditions": [
              {
                "ConditionSource": 30,
                "ConditionType": 2,
                "ConditionTarget": 0,
                "FloatValue": 5.0,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "d7f62166bdea255418f0e03a2caee50e"
                },
                "DayTimeSpan": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "TechReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "EntityCategoryValue": {
                  "MainCategory": 0,
                  "UnitCategory": 0,
                  "StructureCategory": 0,
                  "MaterialCategory": 0,
                  "ResourceLevel": 0
                },
                "WeaponTypeValue": 0,
                "MaterialCategoryValue": 0,
                "ItemCategory": 0
              },
              {
                "ConditionSource": 30,
                "ConditionType": 2,
                "ConditionTarget": 0,
                "FloatValue": 5.0,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "7ddf307776df4ec40a810919769f638c"
                },
                "DayTimeSpan": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "TechReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "EntityCategoryValue": {
                  "MainCategory": 0,
                  "UnitCategory": 0,
                  "StructureCategory": 0,
                  "MaterialCategory": 0,
                  "ResourceLevel": 0
                },
                "WeaponTypeValue": 0,
                "MaterialCategoryValue": 0,
                "ItemCategory": 0
              },
              {
                "ConditionSource": 30,
                "ConditionType": 2,
                "ConditionTarget": 0,
                "FloatValue": 12.0,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "ce3629d563cd43b49a620c3b87ca5b08"
                },
                "DayTimeSpan": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "TechReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": ""
                },
                "EntityCategoryValue": {
                  "MainCategory": 0,
                  "UnitCategory": 0,
                  "StructureCategory": 0,
                  "MaterialCategory": 0,
                  "ResourceLevel": 0
                },
                "WeaponTypeValue": 0,
                "MaterialCategoryValue": 0,
                "ItemCategory": 0
              }
            ],
            "SharedConditionals": []
          },
          "SubConditionGroups": []
        },
        "CastOptions": [
          {
            "Active": 1,
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -2369814442058867028
            },
            "Probability": 1,
            "AggroFilter": 1,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 15.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 3.5
            },
            "TieBreaker": {
              "Source": 0,
              "Pick": 2
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [],
                "SharedConditionals": [
                  {
                    "m_FileID": 0,
                    "m_PathID": -1383538274320717863
                  }
                ]
              },
              "SubConditionGroups": []
            }
          }
        ]
      }
    ]
  }
}