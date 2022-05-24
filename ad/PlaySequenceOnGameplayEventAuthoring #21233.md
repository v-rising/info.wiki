{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": 5110277964856942166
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
        "EventId": "Destroy"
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
      "m_PathID": 8522011565050312652
    },
    "OverrideData": {
      "PlayOnStealthedUnits": 0,
      "PlayInFlyMode": 0,
      "AnimationCollectionGUID": "",
      "ParticleNodeOverrides": [
        {
          "NodeGuid": "462cfcb4-186e-4f6e-9831-923e2a9ce53a",
          "UseOverride": 1,
          "UseDuration_Override": 0,
          "Duration_Override": 1.0,
          "_Version": 1,
          "GUID": "2bff0bd570eee4942b48febcdbf113f9",
          "ParticleSystem": {
            "m_FileID": 15,
            "m_PathID": 245337806865370067
          },
          "UseScale_Override": 1,
          "Scale_Override": {
            "x": 0.75,
            "y": 0.75,
            "z": 0.75
          },
          "VisualEffectParameters": [
            {
              "BlackboardValueType": 1,
              "Value": {
                "Guid": "",
                "DefaultValue": {
                  "Int4Value": {
                    "x": 1060320051,
                    "y": 0,
                    "z": 0,
                    "w": 0
                  }
                }
              },
              "EffectName": "VFX_ShapeshiftCast",
              "Name": "seq Area Height",
              "UseOverride": 1
            },
            {
              "BlackboardValueType": 1,
              "Value": {
                "Guid": "",
                "DefaultValue": {
                  "Int4Value": {
                    "x": 1060320051,
                    "y": 0,
                    "z": 0,
                    "w": 0
                  }
                }
              },
              "EffectName": "VFX_ShapeshiftCast",
              "Name": "seq AreaSize",
              "UseOverride": 1
            }
          ]
        }
      ],
      "ScreenShakeNodeOverrides": [
        {
          "NodeGuid": "073e367d-9c81-4a79-b43b-81f36c164cee",
          "UseOverride": 0,
          "UseDuration_Override": 0,
          "Duration_Override": 0.4,
          "_Version": 1,
          "GUID": "d79e68e0e250f3744ae9e69fc02ababc",
          "ScreenShakeComponent": {
            "m_FileID": 0,
            "m_PathID": 4569281304564724979
          },
          "UseMinRange_Override": 0,
          "MinRange_Override": 1.0,
          "UseMaxRange_Override": 0,
          "MaxRange_Override": 2.0,
          "UseForce_Override": 0,
          "Force_Override": 0.5,
          "UseSideForce_Override": 0,
          "SideForce_Override": 0.2
        }
      ],
      "MaterialChangeNodeOverrides": [],
      "SoundNodeOverrides": [
        {
          "NodeGuid": "9033d533-982f-4f93-8099-561c433f73e5",
          "UseOverride": 0,
          "UseDuration_Override": 0,
          "Duration_Override": 0.0,
          "_Version": 1,
          "Event": {
            "Guid": "e02c4c19-6e7d-4ff6-b08a-78777831b926",
            "EventPath": "event:/SFX/Shared/NPC/Battlerite/Psycopomp/Unit_BTR_Psychopomp_SoulTransfer_Impact"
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
          "Guid": "4db8edac-56f2-4825-84e2-b99c9c1be3aa",
          "UseOverride": 1,
          "_Version": 1,
          "DefaultValue": {
            "Int4Value": {
              "x": 1065353216,
              "y": 0,
              "z": 0,
              "w": 0
            }
          }
        },
        {
          "Guid": "bda04516-8ac2-4c85-a8ed-5b5ad34b1fe0",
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
  "SequencePosition": 1,
  "SequenceRotation": 1
}