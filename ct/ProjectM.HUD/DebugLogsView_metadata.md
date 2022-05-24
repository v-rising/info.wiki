Type: ProjectM.UI.DebugLogsView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: LogsText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x18
		Has Default: False

	Field: WarningsText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ErrorsText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ExceptionsText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _LogsText
		Type: StunShared.UI.MemoizedLogsCountText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _WarningsText
		Type: StunShared.UI.MemoizedLogsCountText
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ErrorsText
		Type: StunShared.UI.MemoizedLogsCountText
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _ExceptionsText
		Type: StunShared.UI.MemoizedLogsCountText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _ClientWorld
		Type: Unity.Entities.World
		Offset in Defining Type: 0x98
		Has Default: False

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D98660
		Ram Offset 0x182d99860
		Virtual Method Slot: 65535

	Method: GetServerLogs:
		Accessibility: Private
		Return Type: ProjectM.ServerDebugLogs
		File Offset 0x02D98590
		Ram Offset 0x182d99790
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
