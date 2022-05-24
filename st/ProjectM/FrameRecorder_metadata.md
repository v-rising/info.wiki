Type: ProjectM.FrameRecorder:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.FrameRecorder/<RecordFrameInternal>d__5

	Field: OnFrameRecorded
		Type: System.Action`1<UnityEngine.Texture2D>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Resolution
		Type: UnityEngine.Resolution
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RecordEveryFrame
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: EnforceRgb24
		Type: System.Boolean
		Offset in Defining Type: 0x2D
		Has Default: False

	Method: GetOrAdd:
		Accessibility: Public
		Return Type: ProjectM.FrameRecorder
		File Offset 0x048FA2E0
		Ram Offset 0x1848faee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: RecordFrameInternal:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x048FA420
		Ram Offset 0x1848fb020
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048FA3A0
		Ram Offset 0x1848fafa0
		Virtual Method Slot: 65535

	Method: RecordThisFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048FA490
		Ram Offset 0x1848fb090
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
