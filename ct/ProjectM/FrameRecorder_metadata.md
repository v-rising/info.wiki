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
		File Offset 0x02263400
		Ram Offset 0x182264600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: RecordFrameInternal:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x02263540
		Ram Offset 0x182264740
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022634C0
		Ram Offset 0x1822646c0
		Virtual Method Slot: 65535

	Method: RecordThisFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022635B0
		Ram Offset 0x1822647b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
