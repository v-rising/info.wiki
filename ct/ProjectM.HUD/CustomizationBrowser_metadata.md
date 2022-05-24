Type: ProjectM.CustomizationBrowser:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: GenderIndex
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FaceIndex
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: HairStyleIndex
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FeatureIndex
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: AccessoryIndex
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SkinColorIndex
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: HairColorIndex
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: EyeColorIndex
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: RotationNode
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CharacterSpawnNode
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x40
		Has Default: False

	Field: GenderCollection
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x48
		Has Default: False

	Field: EquipmentCollection
		Type: ProjectM.DefaultEquipmentCollection
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ModelInstance
		Type: ProjectM.HybridEquipmentUser
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _ModelChanged
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _PrevFaceKey
		Type: ProjectM.AttachmentKey
		Offset in Defining Type: 0x64
		Has Default: False

	Field: _PrevHairKey
		Type: ProjectM.AttachmentKey
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _PrevFeatureKey
		Type: ProjectM.AttachmentKey
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: _PrevAccessoryKey
		Type: ProjectM.AttachmentKey
		Offset in Defining Type: 0x88
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D92BB0
		Ram Offset 0x182d93db0
		Virtual Method Slot: 65535

	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D93740
		Ram Offset 0x182d94940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: genderIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: skintoneColorIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: faceIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: eyeColorIndex
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: hairIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: hairColorIndex
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: featuresIndex
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: accessoryIndex
			Type: System.Int32
			Default Value: 
	Method: SetData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D92BE0
		Ram Offset 0x182d93de0
		Virtual Method Slot: 65535

	Method: SetDefaultEquipment:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D93830
		Ram Offset 0x182d94a30
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
