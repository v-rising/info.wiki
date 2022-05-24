{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": 6973094772545916734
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
        "Name": "Chaos Rage Charges",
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
              "m_PathID": -5719936026516997944
            },
            "Probability": 20,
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
              "Max": 18.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 4.0,
              "Max": 0.5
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
                    "ConditionType": 0,
                    "ConditionTarget": 0,
                    "FloatValue": 6.0,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "c2be501812bec394fa793f621c85b06b"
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
            "Name": "",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -2259933228297119959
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
              "Max": 5.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 4.0,
              "Max": 0.5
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
                    "ConditionSource": 31,
                    "ConditionType": 0,
                    "ConditionTarget": 0,
                    "FloatValue": 0.6,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "5bbae1aeef1310e4ab12bb8bd0055194"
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
        "Name": "Combat",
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
            "Name": "Chaos Rage",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 669846686658075714
            },
            "Probability": 5,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.2,
              "DelayMax": 0.2
            },
            "Range": {
              "Min": 0.0,
              "Max": 15.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 30.0,
              "Max": 30.0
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
                    "m_PathID": 4453433428726379119
                  }
                ]
              },
              "SubConditionGroups": []
            }
          },
          {
            "Active": 1,
            "Name": "Chaos Parry",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 305746576279199285
            },
            "Probability": 20,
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
              "Max": 10.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 6.0,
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
                "Conditions": [
                  {
                    "ConditionSource": 31,
                    "ConditionType": 5,
                    "ConditionTarget": 0,
                    "FloatValue": 8.0,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "ebbd4757c1380f5479aa478e27cd0cc2"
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
                    "FloatValue": 0.7,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "75b7544779d53c04982a3da08c120356"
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
                    "ConditionSource": 45,
                    "ConditionType": 2,
                    "ConditionTarget": 0,
                    "FloatValue": 2.0,
                    "BoolValue": 0,
                    "IntValue": 1,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "75b7544779d53c04982a3da08c120356"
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
            "Name": "Chaos Shield Slam",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 3901831899205376153
            },
            "Probability": 5,
            "AggroFilter": 1,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.2,
              "DelayMax": 0.2
            },
            "Range": {
              "Min": 0.0,
              "Max": 4.5
            },
            "Cooldown": {
              "Random": 0,
              "Min": 4.0,
              "Max": 10.0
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
            "Name": "Melee Swing 01",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 5040692594552019661
            },
            "Probability": 3,
            "AggroFilter": 1,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.2,
              "DelayMax": 0.2
            },
            "Range": {
              "Min": 0.0,
              "Max": 2.5
            },
            "Cooldown": {
              "Random": 0,
              "Min": 4.0,
              "Max": 2.5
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
            "Name": "Chaos Charge",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -1692697667288099968
            },
            "Probability": 10,
            "AggroFilter": 0,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.2,
              "DelayMax": 0.2
            },
            "Range": {
              "Min": 0.0,
              "Max": 14.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 4.0,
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
                      "AssetGuid": "75b7544779d53c04982a3da08c120356"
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
                    "FloatValue": 0.8,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "75b7544779d53c04982a3da08c120356"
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
                      "AssetGuid": "75b7544779d53c04982a3da08c120356"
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
            "Name": "Chaos Charge",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": -5903343894160744419
            },
            "Probability": 30,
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
              "Max": 20.0
            },
            "Cooldown": {
              "Random": 0,
              "Min": 4.0,
              "Max": 80.0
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
                    "FloatValue": 0.6,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "75b7544779d53c04982a3da08c120356"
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
                    "FloatValue": 0.6,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "75b7544779d53c04982a3da08c120356"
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