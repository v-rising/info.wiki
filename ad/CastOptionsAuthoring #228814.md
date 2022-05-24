{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": -1925883449628508517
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
        "Name": "Strafe Roll State",
        "Conditional": {
          "RootGroup": {
            "LogicGate": 0,
            "SubGroupsIndexes": [],
            "Conditions": [
              {
                "ConditionSource": 7,
                "ConditionType": 0,
                "ConditionTarget": 0,
                "FloatValue": 0.0,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "f23de1da8e2553749991f40484e626b1"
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
            "Name": "Crossbow Low  Health",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 1776273040063422511
            },
            "Probability": 100,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.1
            },
            "Range": {
              "Min": 0.0,
              "Max": 20.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
              "Max": 0.0
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 2
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 1,
                    "ConditionType": 3,
                    "ConditionTarget": 0,
                    "FloatValue": 0.5,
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
          }
        ]
      },
      {
        "Active": 1,
        "Name": "Range",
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
            "Name": "Fire Bomb",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 3460439939724042516
            },
            "Probability": 20,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.1
            },
            "Range": {
              "Min": 0.0,
              "Max": 8.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 10.0,
              "Max": 15.0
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
                    "FloatValue": 0.6,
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
            "Name": "Crossbow Mid Health",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 881836475529864525
            },
            "Probability": 2,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.1
            },
            "Range": {
              "Min": 5.0,
              "Max": 10.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 3.0,
              "Max": 6.0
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
                    "FloatValue": 0.7,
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
          }
        ]
      },
      {
        "Active": 1,
        "Name": "Melee",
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
            "Name": "Horizontal",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -6558040925009210945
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
              "Max": 3.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 1.0,
              "Max": 3.0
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
            "Name": "Vertical",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -527922063549248467
            },
            "Probability": 5,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.1
            },
            "Range": {
              "Min": 0.0,
              "Max": 3.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 0.5,
              "Max": 1.5
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 0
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
            "Name": "Leap",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -1198182618221052824
            },
            "Probability": 50,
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
              "Min": 3.0,
              "Max": 8.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 3.0,
              "Max": 6.0
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 2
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
                    "FloatValue": 0.8,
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
            "Name": "Roll Mid Health",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -2472332857580646962
            },
            "Probability": 75,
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
              "Min": 0.5,
              "Max": 8.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 4.0,
              "Max": 6.0
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 2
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
                    "FloatValue": 0.85,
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
                  },
                  {
                    "ConditionSource": 1,
                    "ConditionType": 2,
                    "ConditionTarget": 0,
                    "FloatValue": 0.4,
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
            "Name": "Roll Low  Health",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -2472332857580646962
            },
            "Probability": 75,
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
              "Min": 0.5,
              "Max": 8.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 1.0,
              "Max": 2.5
            },
            "TieBreaker": {
              "Source": 1,
              "Pick": 2
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [],
                "Conditions": [
                  {
                    "ConditionSource": 1,
                    "ConditionType": 3,
                    "ConditionTarget": 0,
                    "FloatValue": 0.4,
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
          }
        ]
      }
    ]
  }
}