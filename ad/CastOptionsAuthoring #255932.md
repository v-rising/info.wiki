{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": -2983569566849786924
  },
  "m_Enabled": 1,
  "m_Script": {
    "m_FileID": 0,
    "m_PathID": -8050484027818119323
  },
  "m_Name": "",
  "State": 2,
  "CastOptionGroups": {
    "array": [
      {
        "Active": 1,
        "Name": "Landing",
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
            "Name": "Land",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 7004691454207944789
            },
            "Probability": 2,
            "AggroFilter": 2,
            "AngleRequirement": 0,
            "IgnoreCooldown": 0,
            "IgnoreLineOfSight": 1,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 20.0,
              "DelayMax": 80.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 30.0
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
                    "ConditionTarget": 2,
                    "FloatValue": 0.0,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "a4e66f4dc6f7a21418b388581e94c304"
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
                    "ConditionSource": 22,
                    "ConditionType": 0,
                    "ConditionTarget": 1,
                    "FloatValue": 0.0,
                    "BoolValue": 0,
                    "IntValue": 0,
                    "PrefabReferenceValue": {
                      "_TrashData": 0,
                      "AssetGuid": "ed1758ad6f0221e40aa9612f1fab6045"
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
      }
    ]
  }
}