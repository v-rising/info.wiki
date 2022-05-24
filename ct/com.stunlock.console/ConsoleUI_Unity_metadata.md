Type: Engine.Console.Unity.ConsoleUI_Unity:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Engine.Console.IConsoleUI

	Nested Types:
		Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage
		Engine.Console.Unity.ConsoleUI_Unity/<>c

	Static Field: MAX_TEXT_LENGTH
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10000

	Static Field: FirstTimeBetweenSuggestionBoxMoves
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.5

	Static Field: TimeBetweenSuggestionBoxMoves
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.05

	Static Field: TimeBetweenRowAddition
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.01

	Field: UICanvas
		Type: UnityEngine.Canvas
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ScrollArea
		Type: UnityEngine.UI.ScrollRect
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ConsoleTextLabel
		Type: UnityEngine.UI.Text
		Offset in Defining Type: 0x30
		Has Default: False

	Field: InputBox
		Type: Engine.Console.Unity.UIHelper.ConsoleInputField
		Offset in Defining Type: 0x38
		Has Default: False

	Field: SuggestionBoxParent
		Type: UnityEngine.UI.Text
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ScrollBar
		Type: UnityEngine.UI.Scrollbar
		Offset in Defining Type: 0x48
		Has Default: False

	Field: DescriptionText
		Type: UnityEngine.UI.Text
		Offset in Defining Type: 0x50
		Has Default: False

	Field: SuggestionText
		Type: UnityEngine.UI.Text
		Offset in Defining Type: 0x58
		Has Default: False

	Field: SelectedSuggestionHighlight
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x60
		Has Default: False

	Field: SuggestionPanel
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x68
		Has Default: False

	Field: TryCommand
		Type: System.Action`2<System.String,System.Boolean>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ManualVisibilityHandling
		Type: System.Boolean
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _Messages
		Type: System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _UnwrittenMessages
		Type: System.Int32
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _DequeueRowTimer
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: _MoveSuggestionTimer
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _ManualTextEdit
		Type: System.Boolean
		Offset in Defining Type: 0x94
		Has Default: False

	Field: _CurrentConsoleText
		Type: System.String
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _ConsoleUIHelper
		Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _ConsoleKeyWasPressed
		Type: System.Boolean
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <Visible>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0xA9
		Has Default: False

	Method: CreateConsoleInstance:
		Accessibility: Public
		Return Type: Engine.Console.Unity.ConsoleUI_Unity
		File Offset 0x040B86F0
		Ram Offset 0x1840b98f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: font
			Type: UnityEngine.Font
			Default Value: 
	Method: add_TryCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040BBB80
		Ram Offset 0x1840bcd80
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: System.Action`2<System.String, System.Boolean>
			Default Value: 
	Method: remove_TryCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040BBC40
		Ram Offset 0x1840bce40
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: System.Action`2<System.String, System.Boolean>
			Default Value: 
	Method: get_CurrentSuggestion:
		Accessibility: Public
		Return Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
		File Offset 0x040BBC20
		Ram Offset 0x1840bce20
		Virtual Method Slot: 65535

	Method: get_Visible:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0409FD40
		Ram Offset 0x1840a0f40
		Virtual Method Slot: 7

	Method: set_Visible:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040BBCE0
		Ram Offset 0x1840bcee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B9570
		Ram Offset 0x1840ba770
		Virtual Method Slot: 65535

	Method: InitializeFont:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B8EE0
		Ram Offset 0x1840ba0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: font
			Type: UnityEngine.Font
			Default Value: 
	Method: Engine.Console.IConsoleUI.ClearConsole:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B8DB0
		Ram Offset 0x1840b9fb0
		Virtual Method Slot: 11

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040BB000
		Ram Offset 0x1840bc200
		Virtual Method Slot: 65535

	Method: UpdateInput:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040BA210
		Ram Offset 0x1840bb410
		Virtual Method Slot: 65535

	Method: TryMoveSuggestion:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x040B9FE0
		Ram Offset 0x1840bb1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: upKeyCode
			Type: UnityEngine.KeyCode
			Default Value: 
		Parameter 1:
			Name: downKeyCode
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: WriteFormattedConsoleLine:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040BB9C0
		Ram Offset 0x1840bcbc0
		Virtual Method Slot: 10

		Parameter 0:
			Name: text
			Type: System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>
			Default Value: 
	Method: TryDequeueTextRow:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B9F80
		Ram Offset 0x1840bb180
		Virtual Method Slot: 65535

	Method: UpdateText:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040BAE80
		Ram Offset 0x1840bc080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newText
			Type: System.String
			Default Value: 
	Method: CountInstances:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x040B8660
		Ram Offset 0x1840b9860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: str
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: toMatch
			Type: System.String
			Default Value: 
	Method: DequeueAndGetRow:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x040B8CD0
		Ram Offset 0x1840b9ed0
		Virtual Method Slot: 65535

	Method: DequeueAllRows:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B8840
		Ram Offset 0x1840b9a40
		Virtual Method Slot: 65535

	Method: AddRow:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x040B8090
		Ram Offset 0x1840b9290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: rowToAdd
			Type: System.String
			Default Value: 
	Method: TrimTooLongText:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x040B9A90
		Ram Offset 0x1840bac90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: originalText
			Type: System.String
			Default Value: 
	Method: InputBox_ValueChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B8F70
		Ram Offset 0x1840ba170
		Virtual Method Slot: 65535

	Method: _ConsoleUIHelper_TextChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040BBAF0
		Ram Offset 0x1840bccf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: caretAction
			Type: Engine.Console.GameEngineImplementation.CaretAction
			Default Value: 
	Method: _ConsoleUIHelper_SuggestionChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040BBAE0
		Ram Offset 0x1840bcce0
		Virtual Method Slot: 65535

	Method: SetInputBoxValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B9040
		Ram Offset 0x1840ba240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: caretAction
			Type: Engine.Console.GameEngineImplementation.CaretAction
			Default Value: 
	Method: ConvertToRichText:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x040B8390
		Ram Offset 0x1840b9590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: consoleText
			Type: System.String
			Default Value: 
	Method: ConvertToRichText:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x040B8470
		Ram Offset 0x1840b9670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>
			Default Value: 
	Method: ColorFormatString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x040B8100
		Ram Offset 0x1840b9300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: Engine.Console.GameEngineImplementation.ColorizedTextChunk
			Default Value: 
	Method: _ConsoleUIHelper_RunCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040BBA70
		Ram Offset 0x1840bcc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: showInConsole
			Type: System.Boolean
			Default Value: True
	Method: Show:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B94A0
		Ram Offset 0x1840ba6a0
		Virtual Method Slot: 8

	Method: Hide:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B8EB0
		Ram Offset 0x1840ba0b0
		Virtual Method Slot: 9

	Method: UpdateInformationPanel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040BA0B0
		Ram Offset 0x1840bb2b0
		Virtual Method Slot: 65535

	Method: UpdateSuggestionBox:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040BA880
		Ram Offset 0x1840bba80
		Virtual Method Slot: 65535

	Method: Engine.Console.IConsoleUI.TryCreateKeybinding:
		Accessibility: Private
		Return Type: Engine.Console.GameEngineImplementation.IKeybinding
		File Offset 0x040B8E40
		Ram Offset 0x1840ba040
		Virtual Method Slot: 4

		Parameter 0:
			Name: keybindingString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: scriptToRun
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040BBB00
		Ram Offset 0x1840bcd00
		Virtual Method Slot: 65535
