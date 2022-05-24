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
		File Offset 0x02872870
		Ram Offset 0x182873470
		Virtual Method Slot: 65535

	Method: GetLocalAndInheritedKeybindingEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1/Enumerator<Engine.Console.GameEngineImplementation.IKeybinding>
		File Offset 0x02872800
		Ram Offset 0x182873400
		Virtual Method Slot: 65535

	Method: get_ProfileName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: get_Aliases:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.ConsoleAlias>
		File Offset 0x0010D660
		Ram Offset 0x18010e260
		Virtual Method Slot: 65535

	Method: get_Keybindings:
		Accessibility: Public
		Return Type: Engine.Console.KeybindingEnumerator
		File Offset 0x028756C0
		Ram Offset 0x1828762c0
		Virtual Method Slot: 65535

	Method: get_LocalAliases:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.ConsoleAlias>
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: get_LocalKeybindings:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.IKeybinding>
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: add_ActiveAliasesUpdated:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028754C0
		Ram Offset 0x1828760c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: remove_ActiveAliasesUpdated:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028756F0
		Ram Offset 0x1828762f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: get_ExtendedProfile:
		Accessibility: Public
		Return Type: Engine.Console.ConsoleProfile
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02874F30
		Ram Offset 0x182875b30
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
		File Offset 0x02873300
		Ram Offset 0x182873f00
		Virtual Method Slot: 65535

	Method: SetProfileToExtend:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02873820
		Ram Offset 0x182874420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: otherProfileName
			Type: System.String
			Default Value: 
	Method: LoadExtendedProfile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028728E0
		Ram Offset 0x1828734e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: otherProfileName
			Type: System.String
			Default Value: 
	Method: UpdateAliasList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02874810
		Ram Offset 0x182875410
		Virtual Method Slot: 65535

	Method: TryCreateAlias:
		Accessibility: Public
		Return Type: Engine.Console.ConsoleAlias
		File Offset 0x02873990
		Ram Offset 0x182874590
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
		File Offset 0x02874180
		Ram Offset 0x182874d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aliasString
			Type: System.String
			Default Value: 
	Method: UpdateKeybindingList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02874BB0
		Ram Offset 0x1828757b0
		Virtual Method Slot: 65535

	Method: TryCreateKeybinding:
		Accessibility: Public
		Return Type: Engine.Console.GameEngineImplementation.IKeybinding
		File Offset 0x02873BB0
		Ram Offset 0x1828747b0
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
		File Offset 0x02873220
		Ram Offset 0x182873e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: binding
			Type: Engine.Console.GameEngineImplementation.IKeybinding
			Default Value: 
	Method: TryUnregisterKeybinding:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02874700
		Ram Offset 0x182875300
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
		File Offset 0x02875560
		Ram Offset 0x182876160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: Engine.Console.GameEngineImplementation.IKeybinding
			Default Value: 
	Method: ClearTemporaryKeybindings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028725E0
		Ram Offset 0x1828731e0
		Virtual Method Slot: 65535

	Method: TryRemoveKeybinding:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028745B0
		Ram Offset 0x1828751b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keybindingString
			Type: System.String
			Default Value: 
	Method: PrintProfileInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02873190
		Ram Offset 0x182873d90
		Virtual Method Slot: 65535

	Method: PrintProfileContentsInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02872C80
		Ram Offset 0x182873880
		Virtual Method Slot: 65535

	Method: TryGetKeybinding:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02873F30
		Ram Offset 0x182874b30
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