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
		File Offset 0x01FA9470
		Ram Offset 0x181faa070
		Virtual Method Slot: 4

	Method: get_ParentAvatar:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaAvatar
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_ParentAvatar:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.MagicaAvatar
			Default Value: 
	Method: get_HasParent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FA9D90
		Ram Offset 0x181faa990
		Virtual Method Slot: 65535

	Method: get_PartsId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D91EB0
		Ram Offset 0x180d92ab0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FA9160
		Ram Offset 0x181fa9d60
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA9160
		Ram Offset 0x181fa9d60
		Virtual Method Slot: 65535

	Method: CheckOverlappingTransform:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		File Offset 0x01FA8F20
		Ram Offset 0x181fa9b20
		Virtual Method Slot: 65535

	Method: GetBoneDict:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<System.String, UnityEngine.Transform>
		File Offset 0x01FA9270
		Ram Offset 0x181fa9e70
		Virtual Method Slot: 65535

	Method: GetMagicaComponentList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.CoreComponent>
		File Offset 0x01FA9BF0
		Ram Offset 0x181faa7f0
		Virtual Method Slot: 65535

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 5

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA9120
		Ram Offset 0x181fa9d20
		Virtual Method Slot: 6

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x01FA9CA0
		Ram Offset 0x181faa8a0
		Virtual Method Slot: 7

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01FA9480
		Ram Offset 0x181faa080
		Virtual Method Slot: 8

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA9D10
		Ram Offset 0x181faa910
		Virtual Method Slot: 65535
