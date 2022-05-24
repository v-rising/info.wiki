{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": 0
  },
  "m_Enabled": 1,
  "m_Script": {
    "m_FileID": 2,
    "m_PathID": -6261482769787614360
  },
  "m_Name": "new-graph-node",
  "_Version": 1,
  "_IsExposed": 0,
  "_ExposeIdentifier": "",
  "_Guid": "5bf0a8c7-17bf-4643-aaac-f49ba11c1231",
  "_Parent": {
    "m_FileID": 0,
    "m_PathID": 5633936622983119225
  },
  "_Name": "FetchSpeedBasedOnLifetime",
  "_Enabled": 1,
  "_IsInfinite": 0,
  "_Sequence": {
    "m_FileID": 0,
    "m_PathID": -8373568312534974463
  },
  "_DurationParameter": {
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
  "_Duration": 0.0,
  "_GraphData": {
    "m_FileID": 0,
    "m_PathID": -3963061301205457865
  },
  "_InputMappings": [
    {
      "BlackboardValueType": 11,
      "BlackboardValue": {
        "Guid": "9b1c33d6-0a32-4029-a5e6-efdd3856aac6",
        "DefaultValue": {
          "Int4Value": {
            "x": 1,
            "y": 0,
            "z": 0,
            "w": 0
          }
        }
      },
      "GraphInputVisualName": "BaseDurationOnLifetime",
      "GraphInputSocketGuid": "20f681cc-c9e3-4a28-8218-ec5b6c04fbff"
    },
    {
      "BlackboardValueType": 1,
      "BlackboardValue": {
        "Guid": "1fdf2c2b-481d-46b7-85ab-8f06331e9bbb",
        "DefaultValue": {
          "Int4Value": {
            "x": 1077936128,
            "y": 0,
            "z": 0,
            "w": 0
          }
        }
      },
      "GraphInputVisualName": "Lifetime",
      "GraphInputSocketGuid": "223b8ff7-cd87-4d45-b37f-d5bf910a5011"
    }
  ],
  "_OutputMappings": [
    {
      "BlackboardValueType": 1,
      "BlackboardValue": {
        "Guid": "94983759-cca2-41c9-be7a-cef803260915",
        "DefaultValue": {
          "Int4Value": {
            "x": 0,
            "y": 0,
            "z": 0,
            "w": 0
          }
        }
      },
      "GraphInputVisualName": "Speed",
      "GraphInputSocketGuid": "01f8cf61-9c45-41bb-b923-38f61063afd2"
    }
  ]
}