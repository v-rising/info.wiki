Type: MagicaCloth.MagicaAvatar:
	Base Class: 
		MagicaCloth.CoreComponent

	Interfaces:

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: dataReset
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: runtime
		Type: MagicaCloth.MagicaAvatarRuntime
		Offset in Defining Type: 0x40
		Has Default: False

	Field: OnAttachParts
		Type: MagicaCloth.AvatarPartsAttachEvent
		Offset in Defining Type: 0x48
		Has Default: False

	Field: OnDetachParts
		Type: MagicaCloth.AvatarPartsDetachEvent
		Offset in Defining Type: 0x50
		Has Default: False

	Method: AttachAvatarParts:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FAC210
		Ram Offset 0x181face10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: avatarPartsPrefab
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: instanceAction
			Type: System.Action`1<UnityEngine.GameObject>
			Default Value: 
	Method: DetachAvatarParts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FAC390
		Ram Offset 0x181facf90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: partsId
			Type: System.Int32
			Default Value: 
	Method: DetachAvatarParts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FAC310
		Ram Offset 0x181facf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: avatarPartsObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: DetachAvatarParts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FAC4B0
		Ram Offset 0x181fad0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parts
			Type: MagicaCloth.MagicaAvatarParts
			Default Value: 
	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x01FAC500
		Ram Offset 0x181fad100
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 18

	Method: set_DataReset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008BCF60
		Ram Offset 0x1808bdb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_DataReset:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x008BCF30
		Ram Offset 0x1808bdb30
		Virtual Method Slot: 65535

	Method: get_Runtime:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaAvatarRuntime
		File Offset 0x01FAD390
		Ram Offset 0x181fadf90
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FAD0A0
		Ram Offset 0x181fadca0
		Virtual Method Slot: 65535

	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAD050
		Ram Offset 0x181fadc50
		Virtual Method Slot: 23

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FACFB0
		Ram Offset 0x181fadbb0
		Virtual Method Slot: 24

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 25

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FACF60
		Ram Offset 0x181fadb60
		Virtual Method Slot: 26

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAD000
		Ram Offset 0x181fadc00
		Virtual Method Slot: 27

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 35

	Method: GetErrorVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 36

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA0610
		Ram Offset 0x181fa1210
		Virtual Method Slot: 38

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x01FAD0B0
		Ram Offset 0x181fadcb0
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01FAC510
		Ram Offset 0x181fad110
		Virtual Method Slot: 39

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x01FA0650
		Ram Offset 0x181fa1250
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FAD140
		Ram Offset 0x181fadd40
		Virtual Method Slot: 65535
