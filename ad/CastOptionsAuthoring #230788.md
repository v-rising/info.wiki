{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": -8442398402572467700
  },
  "m_Enabled": 1,
  "m_Script": {
    "m_FileID": 0,
    "m_PathID": -8050484027818119323
  },
  "m_Name": "",
  "State": 262144,
  "CastOptionGroups": {
    "array": [
      {
        "Active": 1,
        "Name": "Teleport",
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
            "Name": "Teleport",
            "Ability": {
              "m_FileID": 0,
              "m_PathID": 1182703543394454443
            },
            "Probability": 1,
            "AggroFilter": 2,
            "AngleRequirement": 0,
            "IgnoreCooldown": 2,
            "IgnoreLineOfSight": 0,
            "InterruptOnTargetDeath": 0,
            "SuccessDelay": {
              "DelayMin": 0.5,
              "DelayMax": 2.0
            },
            "Range": {
              "Min": 0.0,
              "Max": 12.0
            },
            "Cooldown": {
              "Random": 1,
              "Min": 10.0,
              "Max": 14.0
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
          }
        ]
      }
    ]
  }
}