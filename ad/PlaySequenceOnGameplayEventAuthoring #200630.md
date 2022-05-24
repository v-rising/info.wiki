{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": -8225520640424387062
  },
  "m_Enabled": 1,
  "m_Script": {
    "m_FileID": 3,
    "m_PathID": -2074239800944850231
  },
  "m_Name": "",
  "EventIds": {
    "array": [
      {
        "GameplayEventType": 0,
        "EventId": "SpawnEvent"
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
      "m_FileID": 3,
      "m_PathID": 3818870555349532021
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
          "GUID": "ab459a2abe03dd84d83f5ae898fad6fe",
          "ParticleSystem": {
            "m_FileID": 17,
            "m_PathID": -7980455769992724322
          },
          "UseScale_Override": 0,
          "Scale_Override": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          },
          "VisualEffectParameters": [
            {
              "BlackboardValueType": 3,
              "Value": {
                "Guid": "",
                "DefaultValue": {
                  "Int4Value": {
                    "x": 0,
                    "y": 0,
                    "z": 0,
                    "w": 0
                  }
                }
              },
              "EffectName": "VFX_Aoe",
              "Name": "seq Position",
              "UseOverride": 0
            },
            {
              "BlackboardValueType": 3,
              "Value": {
                "Guid": "",
                "DefaultValue": {
                  "Int4Value": {
                    "x": 0,
                    "y": 0,
                    "z": 0,
                    "w": 0
                  }
                }
              },
              "EffectName": "VFX_Aoe",
              "Name": "seq Rotation",
              "UseOverride": 0
            },
            {
              "BlackboardValueType": 1,
              "Value": {
                "Guid": "",
                "DefaultValue": {
                  "Int4Value": {
                    "x": 1065353216,
                    "y": 0,
                    "z": 0,
                    "w": 0
                  }
                }
              },
              "EffectName": "VFX_Aoe",
              "Name": "seq Size",
              "UseOverride": 0
            },
            {
              "BlackboardValueType": 1,
              "Value": {
                "Guid": "",
                "DefaultValue": {
                  "Int4Value": {
                    "x": 1041865114,
                    "y": 0,
                    "z": 0,
                    "w": 0
                  }
                }
              },
              "EffectName": "VFX_Aoe",
              "Name": "seqG Lifetime",
              "UseOverride": 0
            }
          ]
        }
      ],
      "ScreenShakeNodeOverrides": [
        {
          "NodeGuid": "b6449d21-725f-4154-b996-882ffa863159",
          "UseOverride": 0,
          "UseDuration_Override": 0,
          "Duration_Override": 0.0,
          "_Version": 1,
          "GUID": "",
          "ScreenShakeComponent": {
            "m_FileID": 0,
            "m_PathID": 0
          },
          "UseMinRange_Override": 0,
          "MinRange_Override": 0.0,
          "UseMaxRange_Override": 0,
          "MaxRange_Override": 0.0,
          "UseForce_Override": 0,
          "Force_Override": 0.0,
          "UseSideForce_Override": 0,
          "SideForce_Override": 0.0
        }
      ],
      "MaterialChangeNodeOverrides": [],
      "SoundNodeOverrides": [
        {
          "NodeGuid": "7dcd414a-a194-428d-bb4d-c120d53a5183",
          "UseOverride": 1,
          "UseDuration_Override": 0,
          "Duration_Override": 0.0,
          "_Version": 1,
          "Event": {
            "Guid": "57987295-5ffe-4882-94cd-69be83bd102d",
            "EventPath": "event:/_battlerite/FMOD_Characters/CHR_Glutton_Slam_Impact"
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
          "Guid": "2be847ef-52a3-4401-b5b5-7f8a5b7cbbe7",
          "UseOverride": 1,
          "_Version": 1,
          "DefaultValue": {
            "Int4Value": {
              "x": 0,
              "y": 0,
              "z": 1073741824,
              "w": 0
            }
          }
        },
        {
          "Guid": "148b47d3-c42e-45d0-8601-bc6f72617a66",
          "UseOverride": 0,
          "_Version": 1,
          "DefaultValue": {
            "Int4Value": {
              "x": 0,
              "y": 0,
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