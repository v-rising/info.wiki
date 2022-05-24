{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": 4616478018501798566
  },
  "m_Enabled": 1,
  "m_Script": {
    "m_FileID": 0,
    "m_PathID": -1864226618572455846
  },
  "m_Name": "",
  "EventIds": {
    "array": [
      {
        "GameplayEventType": 0,
        "EventId": "HitEnemyPrimary"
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
      "SharedConditionals": []
    },
    "SubConditionGroups": []
  },
  "PrimarySequence": {
    "Sequence": {
      "m_FileID": 0,
      "m_PathID": -1753343344743845567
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
          "GUID": "122e6346b9e491f49881a8394f0ad873",
          "ParticleSystem": {
            "m_FileID": 15,
            "m_PathID": -6287320882099826777
          },
          "UseScale_Override": 1,
          "Scale_Override": {
            "x": 0.5,
            "y": 0.5,
            "z": 0.5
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
      "ScreenShakeNodeOverrides": [
        {
          "NodeGuid": "4b8a5a81-a978-466f-bc3f-05ba38fa60be",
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
          "MinRange_Override": 1.0,
          "UseMaxRange_Override": 0,
          "MaxRange_Override": 2.0,
          "UseForce_Override": 0,
          "Force_Override": 0.2,
          "UseSideForce_Override": 0,
          "SideForce_Override": 0.2
        }
      ],
      "MaterialChangeNodeOverrides": [],
      "SoundNodeOverrides": [
        {
          "NodeGuid": "9033d533-982f-4f93-8099-561c433f73e5",
          "UseOverride": 1,
          "UseDuration_Override": 0,
          "Duration_Override": 0.0,
          "_Version": 1,
          "Event": {
            "Guid": "092b96e4-137a-43e5-9477-5d19466a3e71",
            "EventPath": "event:/SFX/Shared/Weapons/From_Player/Dual_Axes/sfx_weapon_player_dualaxes_hit"
          },
          "UseVolume_Override": 0,
          "Volume_Override": 0.0,
          "UsePitch_Override": 0,
          "Pitch_Override": 0.8,
          "UseCueOnStop_Override": 0,
          "CueOnStop_Override": 0,
          "UseForceStop_Override": 0,
          "ForceStop_Override": 0,
          "UseMinDistance_Override": 0,
          "MinDistance_Override": 0.0,
          "UseMaxDistance_Override": 0,
          "MaxDistance_Override": 0.0
        },
        {
          "NodeGuid": "095e3230-b2a7-439a-899a-50725d14118e",
          "UseOverride": 0,
          "UseDuration_Override": 0,
          "Duration_Override": 0.0,
          "_Version": 1,
          "Event": {
            "Guid": "",
            "EventPath": ""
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
          "Guid": "e2ea3c05-0cab-4d13-a941-ba02611485e2",
          "UseOverride": 1,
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
  "ImpactMapping": {
    "m_FileID": 0,
    "m_PathID": -2629247752174431011
  },
  "SequenceRotationSource": 3,
  "SkipMaterialSequence": 0,
  "Scale": 1.0,
  "RandomRotationOffset": 0,
  "RotationOffsetEuler": {
    "x": 0.0,
    "y": -60.0,
    "z": 0.0
  },
  "RotationOffsetEulerMin": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "RotationOffsetEulerMax": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  }
}