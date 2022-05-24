Type: CloudManager:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Static Field: CLOUDMANAGER_ASSET_PATH
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Assets/Resources/CloudManager.asset

	Static Field: CLOUDMANAGER_RESOURCES_PATH
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: CloudManager

	Field: CloudTextures
		Type: UnityEngine.Texture2D[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MovingCloudTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CloudLayer1Size
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CloudLayer2Size
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: EnableInEditor
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: WindSpeed
		Type: UnityEngine.Vector2
		Offset in Defining Type: 0x34
		Has Default: False

	Field: Cloudiness
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: _MagentaTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x40
		Has Default: False

	Method: GetMagentaTexture:
		Accessibility: Private
		Return Type: UnityEngine.Texture2D
		File Offset 0x02475500
		Ram Offset 0x182476700
		Virtual Method Slot: 65535

	Method: CheckResourcesAndLogErrors:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024753F0
		Ram Offset 0x1824765f0
		Virtual Method Slot: 65535

	Method: GetTextureAndMagentaIfMissing:
		Accessibility: Public
		Return Type: UnityEngine.Texture2D
		File Offset 0x02475780
		Ram Offset 0x182476980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetTexture:
		Accessibility: Public
		Return Type: UnityEngine.Texture2D
		File Offset 0x02475810
		Ram Offset 0x182476a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetMovingCloudTexture:
		Accessibility: Public
		Return Type: UnityEngine.Texture2D
		File Offset 0x02475700
		Ram Offset 0x182476900
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02475900
		Ram Offset 0x182476b00
		Virtual Method Slot: 65535
