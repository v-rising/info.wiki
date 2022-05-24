Type: UnityEngine.Experimental.Rendering.SRPBatcherProfiler:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/SRPBMarkers

	Static Field: kAverageStatDuration
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: m_Enable
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_frameCount
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: m_AccDeltaTime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_statsLabel
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_style
		Type: UnityEngine.GUIStyle
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_oldBatcherEnable
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: recordersList
		Type: UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[]
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025CAFB0
		Ram Offset 0x1825cc1b0
		Virtual Method Slot: 65535

	Method: RazCounters:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025CB470
		Ram Offset 0x1825cc670
		Virtual Method Slot: 65535

	Method: ResetStats:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025CB510
		Ram Offset 0x1825cc710
		Virtual Method Slot: 65535

	Method: ToggleStats:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025CB560
		Ram Offset 0x1825cc760
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025CB5C0
		Ram Offset 0x1825cc7c0
		Virtual Method Slot: 65535

	Method: OnGUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025CB290
		Ram Offset 0x1825cc490
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025CBF30
		Ram Offset 0x1825cd130
		Virtual Method Slot: 65535
