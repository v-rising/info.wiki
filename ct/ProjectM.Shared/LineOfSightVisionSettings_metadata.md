Type: ProjectM.LineOfSightVisionSettings:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.LineOfSightVisionSettings/LineOfSightVisionTextureEnum
		ProjectM.LineOfSightVisionSettings/ApplyModeEnum

	Static Field: SETTING_PATH
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Rendering/LineOfSightVisionSettings

	Static Field: EYE_HEIGHT_PLAYERS
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5.2

	Static Field: EYE_HEIGHT_UNITS
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2.4

	Static Field: NORMAL_BLOCKER_HEIGHT
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Field: EyeHeight
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BlockerHeight
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: DepthTestFix
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HistoryFadeSpeed
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: SeeNewVisionSpeed
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Texture
		Type: ProjectM.LineOfSightVisionSettings/LineOfSightVisionTextureEnum
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: PointSamplingRawTexture
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02581270
		Ram Offset 0x182582470
		Virtual Method Slot: 65535
