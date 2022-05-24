{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": -801639324355963492
  },
  "m_Enabled": 1,
  "m_Script": {
    "m_FileID": 0,
    "m_PathID": -2074239800944850231
  },
  "m_Name": "",
  "EventIds": {
    "array": [
      {
        "GameplayEventType": 0,
        "EventId": "ProjectileMiss"
      }
    ]
  },
  "TriggerMultipleTimes": 0,
  "MaxTriggerCount": 0,
  "TriggerCooldown": 0.0,
  "Conditional": {
    "RootGroup": {
      "LogicGate": 0,
      "SubGroupsIndexes": [],
      "Conditions": [],
      "SharedConditionals": []
    },
    "SubConditionGroups": []
  },
  "SequenceField": {
    "Sequence": {
      "m_FileID": 0,
      "m_PathID": -5500641111624245646
    },
    "OverrideData": {
      "PlayOnStealthedUnits": 0,
      "PlayInFlyMode": 0,
      "AnimationCollectionGUID": "",
      "ParticleNodeOverrides": [
        {
          "NodeGuid": "e57919ed-4957-49bf-9b9b-74882110044f",
          "UseOverride": 1,
          "UseDuration_Override": 0,
          "Duration_Override": 0.0,
          "_Version": 1,
          "GUID": "8a4d5757780b0c64fbbfe59e5718cf71",
          "ParticleSystem": {
            "m_FileID": 15,
            "m_PathID": -4639165642872671560
          },
          "UseScale_Override": 0,
          "Scale_Override": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          },
          "VisualEffectParameters": []
        }
      ],
      "ScreenShakeNodeOverrides": [],
      "MaterialChangeNodeOverrides": [],
      "SoundNodeOverrides": [
        {
          "NodeGuid": "318d647f-8d37-45e2-92b4-97806003bd0a",
          "UseOverride": 1,
          "UseDuration_Override": 0,
          "Duration_Override": 0.0,
          "_Version": 1,
          "Event": {
            "Guid": "ae85aaab-625b-461c-bb3c-dc730076577e",
            "EventPath": "event:/abilities/ab_chaos_volley_miss"
          },
          "UseVolume_Override": 0,
          "Volume_Override": 0.0,
          "UsePitch_Override": 0,
          "Pitch_Override": 0.0,
          "UseCueOnStop_Override": 0,
          "CueOnStop_Override": 0,
          "UseForceStop_Override": 0,
          "ForceStop_Override": 0,
          "UseMinDistance_Override": 0,
          "MinDistance_Override": 0.0,
          "UseMaxDistance_Override": 0,
          "MaxDistance_Override": 0.0
        }
      ],
      "AnimationNodeOverrides": [],
      "AnimatorParameterNodeOverrides": [],
      "FullscreenEffectNodeOverrides": [],
      "VoiceNodeOverrides": [],
      "BlackboardParameters": [
        {
          "Guid": "061419ac-1603-4129-b040-456ecdf4d743",
          "UseOverride": 1,
          "_Version": 1,
          "DefaultValue": {
            "Int4Value": {
              "x": 0,
              "y": 1056964608,
              "z": 0,
              "w": 0
            }
          }
        }
      ]
    }
  },
  "SequencePosition": 2,
  "SequenceRotation": 2
}