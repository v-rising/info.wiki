Type: MagicaCloth.MagicaAvatarParts:
	Base Class: 
		MagicaCloth.BaseComponent

	Interfaces:
		MagicaCloth.IDataVerify

	Field: parentAvatar
		Type: MagicaCloth.MagicaAvatar
		Offset in Defining Type: 0x18
		Has Default: False

	Field: boneDict
		Type: System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: magicaComponentList
		Type: System.Collections.Generic.List`1<MagicaCloth.CoreComponent>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x03B15CE0
		Ram Offset 0x183b16ee0
		Virtual Method Slot: 4

	Method: get_ParentAvatar:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaAvatar
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_ParentAvatar:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.MagicaAvatar
			Default Value: 
	Method: get_HasParent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03B16600
		Ram Offset 0x183b17800
		Virtual Method Slot: 65535

	Method: get_PartsId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0256B9F0
		Ram Offset 0x18256cbf0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B159D0
		Ram Offset 0x183b16bd0
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B159D0
		Ram Offset 0x183b16bd0
		Virtual Method Slot: 65535

	Method: CheckOverlappingTransform:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		File Offset 0x03B15790
		Ram Offset 0x183b16990
		Virtual Method Slot: 65535

	Method: GetBoneDict:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<System.String, UnityEngine.Transform>
		File Offset 0x03B15AE0
		Ram Offset 0x183b16ce0
		Virtual Method Slot: 65535

	Method: GetMagicaComponentList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.CoreComponent>
		File Offset 0x03B16460
		Ram Offset 0x183b17660
		Virtual Method Slot: 65535

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 5

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B15990
		Ram Offset 0x183b16b90
		Virtual Method Slot: 6

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03B16510
		Ram Offset 0x183b17710
		Virtual Method Slot: 7

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03B15CF0
		Ram Offset 0x183b16ef0
		Virtual Method Slot: 8

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B16580
		Ram Offset 0x183b17780
		Virtual Method Slot: 65535
