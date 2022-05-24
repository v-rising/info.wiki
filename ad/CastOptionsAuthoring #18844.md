{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": -6537820196206892201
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
        "Name": "Wake Up",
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
            "Name": "Wake Up",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 5702669277172718929
            },
            "Probability": 100,
            "AggroFilter": 2,
            "AngleRequirement": 0,
            "IgnoreCooldown": 3,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 1,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 0.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 2.0,
              "Max": 1.0
            },
            "TieBreaker": {
              "Source": 0,
              "Pick": 2
            },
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
                      "AssetGuid": "242a890afabb0c74595a0e293801192c"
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
            }
          }
        ]
      },
      {
        "Active": 1,
        "Name": "Target Switching",
        "Conditional": {
          "RootGroup": {
            "LogicGate": 0,
            "SubGroupsIndexes": [],
            "Conditions": [
              {
                "ConditionSource": 31,
                "ConditionType": 5,
                "ConditionTarget": 0,
                "FloatValue": 5.0,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "6a2cac7174187064dafe985ba62053d6"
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
            "Name": "Target Switch (closest)",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -321976630787987359
            },
            "Probability": 8,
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
              "Random": 1,
              "Min": 1.0,
              "Max": 1.0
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
            "Name": "Target Switch (low health)",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -321976630787987359
            },
            "Probability": 1,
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
              "Random": 1,
              "Min": 5.0,
              "Max": 5.0
            },
            "TieBreaker": {
              "Source": 0,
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
            "Name": "Target Switch (far away)",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -321976630787987359
            },
            "Probability": 1,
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
              "Random": 1,
              "Min": 5.0,
              "Max": 5.0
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
            "Name": "Target Switch (random close)",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -321976630787987359
            },
            "Probability": 6,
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
              "Max": 4.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 1.5,
              "Max": 1.5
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
          }
        ]
      },
      {
        "Active": 1,
        "Name": "Specials",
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
            "Name": "Area",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 8312747361879279097
            },
            "Probability": 1,
            "AggroFilter": 0,
            "AngleRequirement": 1,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.2,
              "DelayMax": 0.3
            },
            "Range": {
              "Min": 3.0,
              "Max": 3.6
            },
            "Cooldown": {
              "Random": 1,
              "Min": 4.0,
              "Max": 8.0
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
                    "ConditionSource": 7,
                    "ConditionType": 5,
                    "ConditionTarget": 0,
                    "FloatValue": 0.0,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "90fedf3f5b367834cacbb2fed0f681c1"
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
            "Name": "Roar",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -2873346165008715323
            },
            "Probability": 1,
            "AggroFilter": 0,
            "AngleRequirement": 1,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.25,
              "DelayMax": 0.4
            },
            "Range": {
              "Min": 0.0,
              "Max": 5.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 22.0,
              "Max": 30.0
            },
            "TieBreaker": {
              "Source": 0,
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "Dash (combo)",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -6821248184283212538
            },
            "Probability": 20,
            "AggroFilter": 0,
            "AngleRequirement": 1,
            "IgnoreCooldown": 2,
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
              "Pick": 1
            },
            "Conditional": {
              "RootGroup": {
                "LogicGate": 0,
                "SubGroupsIndexes": [
                  1
                ],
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": [
                {
                  "LogicGate": 0,
                  "SubGroupsIndexes": [],
                  "Conditions": [],
                  "SharedConditionals": []
                },
                {
                  "LogicGate": 1,
                  "SubGroupsIndexes": [],
                  "Conditions": [
                    {
                      "ConditionSource": 7,
                      "ConditionType": 0,
                      "ConditionTarget": 1,
                      "FloatValue": 0.0,
                      "BoolValue": 0,
                      "IntValue": 0,
                      "PrefabReferenceValue": {
                        "_TrashData": 0,
                        "AssetGuid": "1e084cc8e6318194ab9d5b4bef35c0e8"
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
                      "ConditionSource": 7,
                      "ConditionType": 0,
                      "ConditionTarget": 1,
                      "FloatValue": 0.0,
                      "BoolValue": 0,
                      "IntValue": 0,
                      "PrefabReferenceValue": {
                        "_TrashData": 0,
                        "AssetGuid": "fb86799682294dd4294ba52a14addabe"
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
                }
              ]
            }
          },
          {
            "Active": 1,
            "Name": "Dash (with haste)",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -6821248184283212538
            },
            "Probability": 2,
            "AggroFilter": 0,
            "AngleRequirement": 1,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.25,
              "DelayMax": 0.5
            },
            "Range": {
              "Min": 3.0,
              "Max": 14.0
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
                  },
                  {
                    "ConditionSource": 7,
                    "ConditionType": 0,
                    "ConditionTarget": 0,
                    "FloatValue": 0.6,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "90fedf3f5b367834cacbb2fed0f681c1"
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
                    "ConditionSource": 7,
                    "ConditionType": 0,
                    "ConditionTarget": 0,
                    "FloatValue": 0.6,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "74e8d49024abeb64ca36167eb5c917b0"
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
            "Name": "Dash (no haste)",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -6821248184283212538
            },
            "Probability": 2,
            "AggroFilter": 0,
            "AngleRequirement": 1,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.25,
              "DelayMax": 0.5
            },
            "Range": {
              "Min": 3.0,
              "Max": 14.0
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
                  },
                  {
                    "ConditionSource": 7,
                    "ConditionType": 5,
                    "ConditionTarget": 0,
                    "FloatValue": 0.6,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "90fedf3f5b367834cacbb2fed0f681c1"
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
        "Name": "Melee",
        "Conditional": {
          "RootGroup": {
            "LogicGate": 0,
            "SubGroupsIndexes": [],
            "Conditions": [
              {
                "ConditionSource": 7,
                "ConditionType": 5,
                "ConditionTarget": 0,
                "FloatValue": 0.0,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "90fedf3f5b367834cacbb2fed0f681c1"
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
            "Name": "Melee",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -4748198020159372249
            },
            "Probability": 3,
            "AggroFilter": 0,
            "AngleRequirement": 1,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 1,
            "SuccessDelay": {
              "DelayMin": 0.1,
              "DelayMax": 0.2
            },
            "Range": {
              "Min": 0.0,
              "Max": 3.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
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
                    "ConditionSource": 7,
                    "ConditionType": 5,
                    "ConditionTarget": 0,
                    "FloatValue": 0.0,
                    "BoolValue": 0,
                    "IntValue": 2,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "74e8d49024abeb64ca36167eb5c917b0"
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
            "Name": "Area",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 8312747361879279097
            },
            "Probability": 1,
            "AggroFilter": 0,
            "AngleRequirement": 1,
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
              "Min": 4.0,
              "Max": 8.0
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
            "Name": "Dash",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -6821248184283212538
            },
            "Probability": 1,
            "AggroFilter": 0,
            "AngleRequirement": 1,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 2.0,
              "Max": 3.0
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
        "Name": "Melee (hasted)",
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
                  "AssetGuid": "90fedf3f5b367834cacbb2fed0f681c1"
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
            "Name": "Melee",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 8893590578008676880
            },
            "Probability": 3,
            "AggroFilter": 0,
            "AngleRequirement": 1,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 1,
            "SuccessDelay": {
              "DelayMin": 0.1,
              "DelayMax": 0.2
            },
            "Range": {
              "Min": 0.0,
              "Max": 3.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 0.0,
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
                    "ConditionSource": 7,
                    "ConditionType": 5,
                    "ConditionTarget": 0,
                    "FloatValue": 0.0,
                    "BoolValue": 0,
                    "IntValue": 2,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "74e8d49024abeb64ca36167eb5c917b0"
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
            "Name": "Area",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 8312747361879279097
            },
            "Probability": 1,
            "AggroFilter": 0,
            "AngleRequirement": 1,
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
              "Min": 4.0,
              "Max": 8.0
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
                    "ConditionSource": 7,
                    "ConditionType": 0,
                    "ConditionTarget": 0,
                    "FloatValue": 0.0,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "74e8d49024abeb64ca36167eb5c917b0"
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
            "Name": "Dash",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -6821248184283212538
            },
            "Probability": 1,
            "AggroFilter": 0,
            "AngleRequirement": 1,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 2.0,
              "Max": 3.0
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
                  },
                  {
                    "ConditionSource": 7,
                    "ConditionType": 0,
                    "ConditionTarget": 0,
                    "FloatValue": 0.6,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "74e8d49024abeb64ca36167eb5c917b0"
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
        "Active": 0,
        "Name": "Melee hasted (Old)",
        "Conditional": {
          "RootGroup": {
            "LogicGate": 0,
            "SubGroupsIndexes": [],
            "Conditions": [
              {
                "ConditionSource": 7,
                "ConditionType": 5,
                "ConditionTarget": 0,
                "FloatValue": 0.0,
                "BoolValue": 0,
                "IntValue": 0,
                "PrefabReferenceValue": {
                  "_TrashData": 0,
                  "AssetGuid": "90fedf3f5b367834cacbb2fed0f681c1"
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
            "Name": "Melee",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 8893590578008676880
            },
            "Probability": 1,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 1,
            "SuccessDelay": {
              "DelayMin": 0.1,
              "DelayMax": 0.2
            },
            "Range": {
              "Min": 0.0,
              "Max": 3.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 0.5,
              "Max": 1.0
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
            "Active": 0,
            "Name": "Dash",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -6821248184283212538
            },
            "Probability": 1,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 1,
            "SuccessDelay": {
              "DelayMin": 0.0,
              "DelayMax": 0.0
            },
            "Range": {
              "Min": 2.0,
              "Max": 3.0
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