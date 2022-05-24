Type: Engine.Console.PublicInterface.ConsoleProfileHandler:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34

	Field: _ProfileUsage
		Type: Engine.Console.ConsoleProfileUsage
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _DefaultProfileName
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ActiveProfile
		Type: Engine.Console.ConsoleProfile
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CreateAliasCommand
		Type: Engine.Console.Commands.CreateAliasCommand
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RemoveAliasCommand
		Type: Engine.Console.Commands.RemoveAliasCommand
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ConsoleProfileSetProfileCommand
		Type: Engine.Console.Commands.ConsoleProfileSetProfileCommand
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ConsoleProfileInfoCommand
		Type: Engine.Console.Commands.ConsoleProfileInfoCommand
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ConsoleProfileExtendCommand
		Type: Engine.Console.Commands.ConsoleProfileExtendCommand
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _KeybindingCreateBindingCommand
		Type: Engine.Console.Commands.KeybindingCreateBindingCommand
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _KeybindingCreateTempBindingCommand
		Type: Engine.Console.Commands.KeybindingCreateBindingCommand
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _KeybindingUnbindCommand
		Type: Engine.Console.Commands.KeybindingUnbindCommand
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _KeybindingClearTempBindingsCommand
		Type: Engine.Console.Commands.KeybindingClearTempBindingsCommand
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _AliasCommands
		Type: System.Collections.Generic.List`1<Engine.Console.ConsoleCommand>
		Offset in Defining Type: 0x70
		Has Default: False

	Method: get_ProfileUsage:
		Accessibility: Public
		Return Type: Engine.Console.ConsoleProfileUsage
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: GetActiveKeybindingsEnumerator:
		Accessibility: Public
		Return Type: Engine.Console.KeybindingEnumerator
		File Offset 0x02870B60
		Ram Offset 0x182871760
		Virtual Method Slot: 65535

	Method: get_ActiveAliases:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.ConsoleAlias>
		File Offset 0x02871CD0
		Ram Offset 0x1828728d0
		Virtual Method Slot: 65535

	Method: Configure:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0286F740
		Ram Offset 0x182870340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: defaultProfileName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: usage
			Type: Engine.Console.ConsoleProfileUsage
			Default Value: 
	Method: ReadActiveConsoleProfile:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x02870CA0
		Ram Offset 0x1828718a0
		Virtual Method Slot: 65535

	Method: SaveActiveConsoleProfile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02870E90
		Ram Offset 0x182871a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: profileName
			Type: System.String
			Default Value: 
	Method: UpdateAliases:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02871850
		Ram Offset 0x182872450
		Virtual Method Slot: 65535

	Method: TryChangeProfile:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02871330
		Ram Offset 0x182871f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: profileName
			Type: System.String
			Default Value: 
	Method: IsValidFilename:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02870BF0
		Ram Offset 0x1828717f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
	Method: TryCreateAlias:
		Accessibility: Assembly
		Return Type: Engine.Console.ConsoleAlias
		File Offset 0x02871610
		Ram Offset 0x182872210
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
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028716D0
		Ram Offset 0x1828722d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: alias
			Type: System.String
			Default Value: 
	Method: PrintProfileInfo:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02870C80
		Ram Offset 0x182871880
		Virtual Method Slot: 65535

	Method: SetProfileToExtend:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02871010
		Ram Offset 0x182871c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: otherProfileName
			Type: System.String
			Default Value: 
	Method: TryGetKeybinding:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02871660
		Ram Offset 0x182872260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keybindString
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
	Method: TryCreateKeybinding:
		Accessibility: Assembly
		Return Type: Engine.Console.GameEngineImplementation.IKeybinding
		File Offset 0x02871630
		Ram Offset 0x182872230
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
	Method: ClearTemporaryKeybindings:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0286F720
		Ram Offset 0x182870320
		Virtual Method Slot: 65535

	Method: TryRemoveKeybinding:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028716F0
		Ram Offset 0x1828722f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keybindingString
			Type: System.String
			Default Value: 
	Method: get_ProfileName:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x02871DB0
		Ram Offset 0x1828729b0
		Virtual Method Slot: 65535

	Method: GetProfileNameSuggestions:
		Accessibility: Assembly
		Return Type: System.Collections.Generic.IEnumerable`1<System.String>
		File Offset 0x02870BA0
		Ram Offset 0x1828717a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02871C30
		Ram Offset 0x182872830
		Virtual Method Slot: 65535
