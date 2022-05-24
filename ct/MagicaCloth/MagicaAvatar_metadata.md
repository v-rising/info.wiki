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
		File Offset 0x03B18A80
		Ram Offset 0x183b19c80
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
		File Offset 0x03B18C00
		Ram Offset 0x183b19e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: partsId
			Type: System.Int32
			Default Value: 
	Method: DetachAvatarParts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B18B80
		Ram Offset 0x183b19d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: avatarPartsObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: DetachAvatarParts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B18D20
		Ram Offset 0x183b19f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parts
			Type: MagicaCloth.MagicaAvatarParts
			Default Value: 
	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x012C81C0
		Ram Offset 0x1812c93c0
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 18

	Method: set_DataReset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E60D30
		Ram Offset 0x180e61f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_DataReset:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7FCD0
		Ram Offset 0x180d80ed0
		Virtual Method Slot: 65535

	Method: get_Runtime:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaAvatarRuntime
		File Offset 0x03B19BE0
		Ram Offset 0x183b1ade0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010306A0
		Ram Offset 0x1810318a0
		Virtual Method Slot: 65535

	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B198B0
		Ram Offset 0x183b1aab0
		Virtual Method Slot: 23

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B19810
		Ram Offset 0x183b1aa10
		Virtual Method Slot: 24

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 25

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B197C0
		Ram Offset 0x183b1a9c0
		Virtual Method Slot: 26

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B19860
		Ram Offset 0x183b1aa60
		Virtual Method Slot: 27

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 35

	Method: GetErrorVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 36

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0CEA0
		Ram Offset 0x183b0e0a0
		Virtual Method Slot: 38

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03B19900
		Ram Offset 0x183b1ab00
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03B18D70
		Ram Offset 0x183b19f70
		Virtual Method Slot: 39

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x03B0CEE0
		Ram Offset 0x183b0e0e0
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B19990
		Ram Offset 0x183b1ab90
		Virtual Method Slot: 65535
