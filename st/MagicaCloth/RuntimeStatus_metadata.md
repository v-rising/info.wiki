Type: MagicaCloth.RuntimeStatus:
	Base Class: 
		System.Object

	Interfaces:

	Field: initStart
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: init
		Type: System.Boolean
		Offset in Defining Type: 0x11
		Has Default: False

	Field: initError
		Type: System.Boolean
		Offset in Defining Type: 0x12
		Has Default: False

	Field: enable
		Type: System.Boolean
		Offset in Defining Type: 0x13
		Has Default: False

	Field: userEnable
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False

	Field: runtimeError
		Type: System.Boolean
		Offset in Defining Type: 0x15
		Has Default: False

	Field: dispose
		Type: System.Boolean
		Offset in Defining Type: 0x16
		Has Default: False

	Field: isActive
		Type: System.Boolean
		Offset in Defining Type: 0x17
		Has Default: False

	Field: <parentStatusSet>k__BackingField
		Type: System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <childStatusSet>k__BackingField
		Type: System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UpdateStatusAction
		Type: System.Action
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DisconnectedAction
		Type: System.Action
		Offset in Defining Type: 0x30
		Has Default: False

	Field: OwnerFunc
		Type: System.Func`1<System.Object>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_parentStatusSet:
		Accessibility: Assembly
		Return Type: System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus>
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_parentStatusSet:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus>
			Default Value: 
	Method: get_childStatusSet:
		Accessibility: Assembly
		Return Type: System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus>
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_childStatusSet:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus>
			Default Value: 
	Method: get_IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A870F0
		Ram Offset 0x181a87cf0
		Virtual Method Slot: 65535

	Method: get_IsInitStart:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00B5F2E0
		Ram Offset 0x180b5fee0
		Virtual Method Slot: 65535

	Method: get_IsInitComplete:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BCDAB0
		Ram Offset 0x180bce6b0
		Virtual Method Slot: 65535

	Method: get_IsInitSuccess:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A87130
		Ram Offset 0x181a87d30
		Virtual Method Slot: 65535

	Method: get_IsInitError:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A87120
		Ram Offset 0x181a87d20
		Virtual Method Slot: 65535

	Method: get_IsDispose:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A87110
		Ram Offset 0x181a87d10
		Virtual Method Slot: 65535

	Method: SetInitStart:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A86CF0
		Ram Offset 0x181a878f0
		Virtual Method Slot: 65535

	Method: SetInitComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A86CD0
		Ram Offset 0x181a878d0
		Virtual Method Slot: 65535

	Method: SetInitError:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A86CE0
		Ram Offset 0x181a878e0
		Virtual Method Slot: 65535

	Method: SetEnable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A86CC0
		Ram Offset 0x181a878c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: SetUserEnable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A86D10
		Ram Offset 0x181a87910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: SetRuntimeError:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A86D00
		Ram Offset 0x181a87900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: SetDispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A86CB0
		Ram Offset 0x181a878b0
		Virtual Method Slot: 65535

	Method: UpdateStatus:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A86E70
		Ram Offset 0x181a87a70
		Virtual Method Slot: 65535

	Method: AddParentStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A86890
		Ram Offset 0x181a87490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: status
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: RemoveParentStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A86C00
		Ram Offset 0x181a87800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: status
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: AddChildStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A86830
		Ram Offset 0x181a87430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: status
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: RemoveChildStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A86B50
		Ram Offset 0x181a87750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: status
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: LinkParentStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A86AC0
		Ram Offset 0x181a876c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: UnlinkParentStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A86D20
		Ram Offset 0x181a87920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: IsParentStatusActive:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01A868F0
		Ram Offset 0x181a874f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A87040
		Ram Offset 0x181a87c40
		Virtual Method Slot: 65535
