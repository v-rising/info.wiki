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
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035D1AA0
		Ram Offset 0x1835d2ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: owner
			Type: UnityEngine.Object
			Default Value: 
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035D1610
		Ram Offset 0x1835d2810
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
		File Offset 0x035D0E50
		Ram Offset 0x1835d2050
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
		File Offset 0x035D1690
		Ram Offset 0x1835d2890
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
		File Offset 0x035D0BE0
		Ram Offset 0x1835d1de0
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
		File Offset 0x035D1970
		Ram Offset 0x1835d2b70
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
		File Offset 0x035D19A0
		Ram Offset 0x1835d2ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Byte[]
			Default Value: 
	Method: GetClip:
		Accessibility: Public
		Return Type: StunShared.UI.Motion2DClip
		File Offset 0x035D19C0
		Ram Offset 0x1835d2bc0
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
		File Offset 0x035D1750
		Ram Offset 0x1835d2950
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
		File Offset 0x035D1860
		Ram Offset 0x1835d2a60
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
		File Offset 0x035D0B60
		Ram Offset 0x1835d1d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: b
			Type: System.Byte[]
			Default Value: 