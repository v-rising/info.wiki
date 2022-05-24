Type: Engine.Console.ConsoleProfile:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Engine.Console.ConsoleProfile/<>c__DisplayClass33_0

	Field: _ProfileToExtend
		Type: Engine.Console.ConsoleProfile
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _ProfileName
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ProfileFolder
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _TemporaryKeybindings
		Type: System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _LocalAliases
		Type: System.Collections.Generic.List`1<Engine.Console.ConsoleAlias>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _LocalKeybindings
		Type: System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _LocalAndInheritedAliasCollection
		Type: System.Collections.Generic.List`1<Engine.Console.ConsoleAlias>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _LocalAndInheritedKeybindingCollection
		Type: System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ActiveAliasesUpdated
		Type: System.Action
		Offset in Defining Type: 0x50
		Has Default: False

	Method: GetTemporaryKeybindingsEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1/Enumerator<Engine.Console.GameEngineImplementation.IKeybinding>
		File Offset 0x040AF330
		Ram Offset 0x1840b0530
		Virtual Method Slot: 65535

	Method: GetLocalAndInheritedKeybindingEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1/Enumerator<Engine.Console.GameEngineImplementation.IKeybinding>
		File Offset 0x040AF2C0
		Ram Offset 0x1840b04c0
		Virtual Method Slot: 65535

	Method: get_ProfileName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_Aliases:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.ConsoleAlias>
		File Offset 0x00C74620
		Ram Offset 0x180c75820
		Virtual Method Slot: 65535

	Method: get_Keybindings:
		Accessibility: Public
		Return Type: Engine.Console.KeybindingEnumerator
		File Offset 0x040B2180
		Ram Offset 0x1840b3380
		Virtual Method Slot: 65535

	Method: get_LocalAliases:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.ConsoleAlias>
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: get_LocalKeybindings:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.IKeybinding>
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: add_ActiveAliasesUpdated:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x040B1F80
		Ram Offset 0x1840b3180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: remove_ActiveAliasesUpdated:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x040B21B0
		Ram Offset 0x1840b33b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: get_ExtendedProfile:
		Accessibility: Public
		Return Type: Engine.Console.ConsoleProfile
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B19F0
		Ram Offset 0x1840b2bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: profileName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: profileFolder
			Type: System.String
			Default Value: 
	Method: Save:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AFDC0
		Ram Offset 0x1840b0fc0
		Virtual Method Slot: 65535

	Method: SetProfileToExtend:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B02E0
		Ram Offset 0x1840b14e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: otherProfileName
			Type: System.String
			Default Value: 
	Method: LoadExtendedProfile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040AF3A0
		Ram Offset 0x1840b05a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: otherProfileName
			Type: System.String
			Default Value: 
	Method: UpdateAliasList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B12D0
		Ram Offset 0x1840b24d0
		Virtual Method Slot: 65535

	Method: TryCreateAlias:
		Accessibility: Public
		Return Type: Engine.Console.ConsoleAlias
		File Offset 0x040B0450
		Ram Offset 0x1840b1650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: alias
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: command
			Type: System.String
			Default Value: 
	Method: TryRemoveAlias:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B0C40
		Ram Offset 0x1840b1e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aliasString
			Type: System.String
			Default Value: 
	Method: UpdateKeybindingList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B1670
		Ram Offset 0x1840b2870
		Virtual Method Slot: 65535

	Method: TryCreateKeybinding:
		Accessibility: Public
		Return Type: Engine.Console.GameEngineImplementation.IKeybinding
		File Offset 0x040B0670
		Ram Offset 0x1840b1870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keybindingString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: scriptToRun
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: temporary
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: overrideExisting
			Type: System.Boolean
			Default Value: 
	Method: RegisterKeybinding:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040AFCE0
		Ram Offset 0x1840b0ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: binding
			Type: Engine.Console.GameEngineImplementation.IKeybinding
			Default Value: 
	Method: TryUnregisterKeybinding:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x040B11C0
		Ram Offset 0x1840b23c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keybindingString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: binding
			Type: Engine.Console.GameEngineImplementation.IKeybinding
			Default Value: 
	Method: binding_OnExecuteKeybinding:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B2020
		Ram Offset 0x1840b3220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: Engine.Console.GameEngineImplementation.IKeybinding
			Default Value: 
	Method: ClearTemporaryKeybindings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AF0A0
		Ram Offset 0x1840b02a0
		Virtual Method Slot: 65535

	Method: TryRemoveKeybinding:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B1070
		Ram Offset 0x1840b2270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keybindingString
			Type: System.String
			Default Value: 
	Method: PrintProfileInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AFC50
		Ram Offset 0x1840b0e50
		Virtual Method Slot: 65535

	Method: PrintProfileContentsInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040AF740
		Ram Offset 0x1840b0940
		Virtual Method Slot: 65535

	Method: TryGetKeybinding:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x040B09F0
		Ram Offset 0x1840b1bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keybindingString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: includeParentKeybinds
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: keybinding
			Type: Engine.Console.GameEngineImplementation.IKeybinding
			Default Value: 