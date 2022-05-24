Type: ProjectM.CurveData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.CurveData/<keyFrames_Time>e__FixedBuffer
		ProjectM.CurveData/<keyFrames_Value>e__FixedBuffer
		ProjectM.CurveData/<keyFrames_InTangent>e__FixedBuffer
		ProjectM.CurveData/<keyFrames_OutTangent>e__FixedBuffer
		ProjectM.CurveData/<segments_a>e__FixedBuffer
		ProjectM.CurveData/<segments_b>e__FixedBuffer
		ProjectM.CurveData/<segments_c>e__FixedBuffer
		ProjectM.CurveData/<segments_d>e__FixedBuffer

	Static Field: MAX_KEY_FRAME_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Field: keyFrameCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: MAX_SEGMENTS_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 31

	Field: keyFrames_Time
		Type: ProjectM.CurveData/<keyFrames_Time>e__FixedBuffer
		Offset in Defining Type: 0x4
		Has Default: False

	Field: keyFrames_Value
		Type: ProjectM.CurveData/<keyFrames_Value>e__FixedBuffer
		Offset in Defining Type: 0x84
		Has Default: False

	Field: keyFrames_InTangent
		Type: ProjectM.CurveData/<keyFrames_InTangent>e__FixedBuffer
		Offset in Defining Type: 0x104
		Has Default: False

	Field: keyFrames_OutTangent
		Type: ProjectM.CurveData/<keyFrames_OutTangent>e__FixedBuffer
		Offset in Defining Type: 0x184
		Has Default: False

	Field: segments_a
		Type: ProjectM.CurveData/<segments_a>e__FixedBuffer
		Offset in Defining Type: 0x204
		Has Default: False

	Field: segments_b
		Type: ProjectM.CurveData/<segments_b>e__FixedBuffer
		Offset in Defining Type: 0x280
		Has Default: False

	Field: segments_c
		Type: ProjectM.CurveData/<segments_c>e__FixedBuffer
		Offset in Defining Type: 0x2FC
		Has Default: False

	Field: segments_d
		Type: ProjectM.CurveData/<segments_d>e__FixedBuffer
		Offset in Defining Type: 0x378
		Has Default: False

	Field: preWrapMode
		Type: UnityEngine.WrapMode
		Offset in Defining Type: 0x3F4
		Has Default: False

	Field: postWrapMode
		Type: UnityEngine.WrapMode
		Offset in Defining Type: 0x3F8
		Has Default: False

	Method: EvaluateSegment:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x013CA220
		Ram Offset 0x1813cae20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: t
			Type: System.Single
			Default Value: 
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CA540
		Ram Offset 0x1813cb140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: duration
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: clamp
			Type: System.Boolean
			Default Value: False
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CA300
		Ram Offset 0x1813caf00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
	Method: ToAnimationCurve:
		Accessibility: Public
		Return Type: UnityEngine.AnimationCurve
		File Offset 0x013CAE80
		Ram Offset 0x1813cba80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flipY
			Type: System.Boolean
			Default Value: 
	Method: FromAnimationCurve:
		Accessibility: Public
		Return Type: ProjectM.CurveData
		File Offset 0x013CA630
		Ram Offset 0x1813cb230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: animationCurve
			Type: UnityEngine.AnimationCurve
			Default Value: 