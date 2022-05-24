{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": -8608649517097145353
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
        "Name": "Follow ups",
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
            "Name": "Melee attack",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 495792871238529578
            },
            "Probability": 1,
            "AggroFilter": 1,
            "AngleRequirement": 0,
            "IgnoreCooldown": 2,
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
              "Min": 2.0,
              "Max": 0.0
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
                    "ConditionSource": 31,
                    "ConditionType": 0,
                    "ConditionTarget": 0,
                    "FloatValue": 2.0,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "e15cd9eb734790f44809314c7ec81326"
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
                    "m_PathID": 4453433428726379119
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
        "Name": "Threasholds",
        "Conditional": {
          "RootGroup": {
            "LogicGate": 0,
            "SubGroupsIndexes": [],
            "Conditions": [
              {
                "ConditionSource": 76,
                "ConditionType": 0,
                "ConditionTarget": 0,
                "FloatValue": 0.0,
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
            "SharedConditionals": []
          },
          "SubConditionGroups": []
        },
        "CastOptions": [
          {
            "Active": 1,
            "Name": "Summon 1",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 4164673853785352290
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
              "Max": 12.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 2.0,
              "Max": 0.0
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
                    "FloatValue": 0.75,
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
                    "ConditionSource": 43,
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 0.0,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "619cff2453d91214ea7df9f462e033db"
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "Summon 2",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 4164673853785352290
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
              "Max": 12.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 2.0,
              "Max": 0.0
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
                    "FloatValue": 0.55,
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
                    "ConditionSource": 43,
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 0.0,
                    "BoolValue": 0,
                    "IntValue": 1,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "619cff2453d91214ea7df9f462e033db"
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "Summon 3",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 4164673853785352290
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
              "Max": 12.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 2.0,
              "Max": 0.0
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
                  },
                  {
                    "ConditionSource": 43,
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 0.0,
                    "BoolValue": 0,
                    "IntValue": 2,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "619cff2453d91214ea7df9f462e033db"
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "Summon 4",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 4164673853785352290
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
              "Max": 12.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 2.0,
              "Max": 0.0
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
                    "FloatValue": 0.3,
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
                    "ConditionSource": 43,
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 0.0,
                    "BoolValue": 0,
                    "IntValue": 3,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "619cff2453d91214ea7df9f462e033db"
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
                    "m_PathID": 4453433428726379119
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
        "Name": "Main",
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
            "Name": "Melee attack",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -1833951655554816618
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
              "Max": 4.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 2.0,
              "Max": 0.0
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "Projectile channel",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 8310179708009075950
            },
            "Probability": 3,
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
              "Min": 5.0,
              "Max": 12.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 8.0,
              "Max": 12.0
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "Cluster AoE",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 4913298608264126599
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
              "Max": 12.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 12.0,
              "Max": 14.0
            },
            "TieBreaker": {
              "Source": 1,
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "PBAoE",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -3150429752099582084
            },
            "Probability": 10,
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
              "Max": 5.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 6.0,
              "Max": 30.0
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
                    "ConditionSource": 45,
                    "ConditionType": 2,
                    "ConditionTarget": 0,
                    "FloatValue": 10.0,
                    "BoolValue": 0,
                    "IntValue": 3,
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
                    "ConditionType": 4,
                    "ConditionTarget": 0,
                    "FloatValue": 0.75,
                    "BoolValue": 0,
                    "IntValue": 3,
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "Web hook",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -8107133047958730086
            },
            "Probability": 2,
            "AggroFilter": 2,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 5.0,
              "Max": 12.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 8.0,
              "Max": 12.0
            },
            "TieBreaker": {
              "Source": 1,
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "Web projectile",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -1232367258571999428
            },
            "Probability": 2,
            "AggroFilter": 2,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 5.0,
              "Max": 12.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 20.0,
              "Max": 22.0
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
                    "FloatValue": 0.55,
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "Summon (low health)",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 4164673853785352290
            },
            "Probability": 3,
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
              "Max": 12.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 25.0,
              "Max": 35.0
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
                    "FloatValue": 0.2,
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
                    "ConditionSource": 76,
                    "ConditionType": 0,
                    "ConditionTarget": 0,
                    "FloatValue": 0.2,
                    "BoolValue": 0,
                    "IntValue": 6,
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
                    "m_PathID": 4453433428726379119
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