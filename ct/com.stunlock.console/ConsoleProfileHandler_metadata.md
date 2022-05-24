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
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: GetActiveKeybindingsEnumerator:
		Accessibility: Public
		Return Type: Engine.Console.KeybindingEnumerator
		File Offset 0x040AD620
		Ram Offset 0x1840ae820
		Virtual Method Slot: 65535

	Method: get_ActiveAliases:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.ConsoleAlias>
		File Offset 0x040AE790
		Ram Offset 0x1840af990
		Virtual Method Slot: 65535

	Method: Configure:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x040AC200
		Ram Offset 0x1840ad400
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
		File Offset 0x040AD760
		Ram Offset 0x1840ae960
		Virtual Method Slot: 65535

	Method: SaveActiveConsoleProfile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040AD950
		Ram Offset 0x1840aeb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: profileName
			Type: System.String
			Default Value: 
	Method: UpdateAliases:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040AE310
		Ram Offset 0x1840af510
		Virtual Method Slot: 65535

	Method: TryChangeProfile:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x040ADDF0
		Ram Offset 0x1840aeff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: profileName
			Type: System.String
			Default Value: 
	Method: IsValidFilename:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x040AD6B0
		Ram Offset 0x1840ae8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
	Method: TryCreateAlias:
		Accessibility: Assembly
		Return Type: Engine.Console.ConsoleAlias
		File Offset 0x040AE0D0
		Ram Offset 0x1840af2d0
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
		File Offset 0x040AE190
		Ram Offset 0x1840af390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: alias
			Type: System.String
			Default Value: 
	Method: PrintProfileInfo:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x040AD740
		Ram Offset 0x1840ae940
		Virtual Method Slot: 65535

	Method: SetProfileToExtend:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x040ADAD0
		Ram Offset 0x1840aecd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: otherProfileName
			Type: System.String
			Default Value: 
	Method: TryGetKeybinding:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x040AE120
		Ram Offset 0x1840af320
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
		File Offset 0x040AE0F0
		Ram Offset 0x1840af2f0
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
		File Offset 0x040AC1E0
		Ram Offset 0x1840ad3e0
		Virtual Method Slot: 65535

	Method: TryRemoveKeybinding:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x040AE1B0
		Ram Offset 0x1840af3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keybindingString
			Type: System.String
			Default Value: 
	Method: get_ProfileName:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x040AE870
		Ram Offset 0x1840afa70
		Virtual Method Slot: 65535

	Method: GetProfileNameSuggestions:
		Accessibility: Assembly
		Return Type: System.Collections.Generic.IEnumerable`1<System.String>
		File Offset 0x040AD660
		Ram Offset 0x1840ae860
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AE6F0
		Ram Offset 0x1840af8f0
		Virtual Method Slot: 65535
