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
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_parentStatusSet:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus>
			Default Value: 
	Method: get_childStatusSet:
		Accessibility: Assembly
		Return Type: System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus>
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_childStatusSet:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus>
			Default Value: 
	Method: get_IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03617A00
		Ram Offset 0x183618c00
		Virtual Method Slot: 65535

	Method: get_IsInitStart:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C76A80
		Ram Offset 0x180c77c80
		Virtual Method Slot: 65535

	Method: get_IsInitComplete:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DCB1E0
		Ram Offset 0x180dcc3e0
		Virtual Method Slot: 65535

	Method: get_IsInitSuccess:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03617A30
		Ram Offset 0x183618c30
		Virtual Method Slot: 65535

	Method: get_IsInitError:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03617A20
		Ram Offset 0x183618c20
		Virtual Method Slot: 65535

	Method: get_IsDispose:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EEFBC0
		Ram Offset 0x182ef0dc0
		Virtual Method Slot: 65535

	Method: SetInitStart:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D41590
		Ram Offset 0x180d42790
		Virtual Method Slot: 65535

	Method: SetInitComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036175F0
		Ram Offset 0x1836187f0
		Virtual Method Slot: 65535

	Method: SetInitError:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03617600
		Ram Offset 0x183618800
		Virtual Method Slot: 65535

	Method: SetEnable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036175E0
		Ram Offset 0x1836187e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: SetUserEnable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03617620
		Ram Offset 0x183618820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: SetRuntimeError:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03617610
		Ram Offset 0x183618810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: SetDispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036175D0
		Ram Offset 0x1836187d0
		Virtual Method Slot: 65535

	Method: UpdateStatus:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03617780
		Ram Offset 0x183618980
		Virtual Method Slot: 65535

	Method: AddParentStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036171B0
		Ram Offset 0x1836183b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: status
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: RemoveParentStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03617520
		Ram Offset 0x183618720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: status
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: AddChildStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03617150
		Ram Offset 0x183618350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: status
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: RemoveChildStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03617470
		Ram Offset 0x183618670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: status
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: LinkParentStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036173E0
		Ram Offset 0x1836185e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: UnlinkParentStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03617630
		Ram Offset 0x183618830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: MagicaCloth.RuntimeStatus
			Default Value: 
	Method: IsParentStatusActive:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03617210
		Ram Offset 0x183618410
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03617950
		Ram Offset 0x183618b50
		Virtual Method Slot: 65535
