Type: ProjectM.UI.SCT_Type:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LifeTime
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Prefix
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Suffix
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DefaultFontSize
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Font
		Type: TMPro.TMP_FontAsset
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Motion
		Type: ProjectM.UI.SCT_Motion
		Offset in Defining Type: 0x58
		Has Default: False

	Field: FormatKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x60
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00F8CF20
		Ram Offset 0x180f8e120
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025CADC0
		Ram Offset 0x1825cbfc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: CopyGUIDHash:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00F8CF20
		Ram Offset 0x180f8e120
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
