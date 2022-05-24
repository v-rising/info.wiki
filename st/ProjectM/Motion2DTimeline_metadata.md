Type: StunShared.UI.Motion2DTimeline:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunShared.UI.Motion2DTimeline/EvaluateData
		StunShared.UI.Motion2DTimeline/<>c

	Field: Clips
		Type: StunShared.UI.Motion2DClip[]
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Owner
		Type: UnityEngine.Object
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: _EvaluateBuffer
		Type: System.Collections.Generic.List`1<StunShared.UI.Motion2DTimeline/EvaluateData>
		Offset in Defining Type: 0xFFFFFFFF80000000
		Has Default: False

	Static Field: _Comparison
		Type: System.Comparison`1<StunShared.UI.Motion2DTimeline/EvaluateData>
		Offset in Defining Type: 0xFFFFFFFF80000008
		Has Default: False

	Method: get_Owner:
		Accessibility: Public
		Return Type: UnityEngine.Object
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF3DA0
		Ram Offset 0x184cf49a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: owner
			Type: UnityEngine.Object
			Default Value: 
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF3910
		Ram Offset 0x184cf4510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bindings
			Type: StunShared.UI.Motion2DTimelineBinding[]
			Default Value: 
		Parameter 1:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: tempBuffer
			Type: System.Collections.Generic.List`1<StunShared.UI.Motion2DTimeline/EvaluateData>
			Default Value: 
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF3150
		Ram Offset 0x184cf3d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bindings
			Type: StunShared.UI.Motion2DTimelineBinding[]
			Default Value: 
		Parameter 1:
			Name: t
			Type: System.Single
			Default Value: 
	Method: Evaluate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CF3990
		Ram Offset 0x184cf4590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bindings
			Type: StunShared.UI.Motion2DTimelineBinding[]
			Default Value: 
		Parameter 1:
			Name: evalData
			Type: StunShared.UI.Motion2DTimeline/EvaluateData
			Default Value: 
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF2EE0
		Ram Offset 0x184cf3ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: binding
			Type: StunShared.UI.Motion2DTimelineBinding
			Default Value: 
		Parameter 1:
			Name: t
			Type: System.Single
			Default Value: 
	Method: GetClipTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CF3C70
		Ram Offset 0x184cf4870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: clip
			Type: StunShared.UI.Motion2DClip
			Default Value: 
	Method: GetClip:
		Accessibility: Public
		Return Type: StunShared.UI.Motion2DClip
		File Offset 0x04CF3CA0
		Ram Offset 0x184cf48a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Byte[]
			Default Value: 
	Method: GetClip:
		Accessibility: Public
		Return Type: StunShared.UI.Motion2DClip
		File Offset 0x04CF3CC0
		Ram Offset 0x184cf48c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetBinding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CF3A50
		Ram Offset 0x184cf4650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clipName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: binding
			Type: StunShared.UI.Motion2DTimelineBinding
			Default Value: 
	Method: GetBinding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CF3B60
		Ram Offset 0x184cf4760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: binding
			Type: StunShared.UI.Motion2DTimelineBinding
			Default Value: 
	Method: ByteArrayEquals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04CF2E60
		Ram Offset 0x184cf3a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: b
			Type: System.Byte[]
			Default Value: 