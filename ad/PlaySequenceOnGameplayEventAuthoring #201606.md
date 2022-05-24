{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": -6664147098517928278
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
        "EventId": "HitEnemy"
      }
    ]
  },
  "TriggerMultipleTimes": 1,
  "MaxTriggerCount": 0,
  "TriggerCooldown": 0.0,
  "Conditional": {
    "RootGroup": {
      "LogicGate": 0,
      "SubGroupsIndexes": [],
      "Conditions": [],
      "SharedConditionals": [
        {
          "m_FileID": 3,
          "m_PathID": -185363741873219234
        },
        {
          "m_FileID": 0,
          "m_PathID": -3799604017816334421
        }
      ]
    },
    "SubConditionGroups": []
  },
  "SequenceField": {
    "Sequence": {
      "m_FileID": 3,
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
          "Duration_Override": 0.0,
          "_Version": 1,
          "GUID": "efbdf917a3245b14b915d97bba7f870e",
          "ParticleSystem": {
            "m_FileID": 17,
            "m_PathID": 6064322964624264063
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
                    "x": 1065353216,
                    "y": 0,
                    "z": 0,
                    "w": 0
                  }
                }
              },
              "EffectName": "VFX_Impact",
              "Name": "seq Lifetime",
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
              "EffectName": "VFX_Impact",
              "Name": "seq Position",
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
              "EffectName": "VFX_Impact",
              "Name": "seq Size",
              "UseOverride": 0
            }
          ]
        }
      ],
      "ScreenShakeNodeOverrides": [],
      "MaterialChangeNodeOverrides": [],
      "SoundNodeOverrides": [
        {
          "NodeGuid": "9033d533-982f-4f93-8099-561c433f73e5",
          "UseOverride": 1,
          "UseDuration_Override": 0,
          "Duration_Override": 0.0,
          "_Version": 1,
          "Event": {
            "Guid": "318cd876-25a2-4b43-8bd4-17962b06c1ac",
            "EventPath": "event:/_battlerite/FMOD_Characters/CHR_SpearMaster_Kunju_Trigger"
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
  "SequencePosition": 0,
  "SequenceRotation": 0
}