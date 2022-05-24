Type: ProjectM.StunDebug.Curve`2:
	Base Class: 
		System.Object

	Interfaces:

	Field: _Keyframes
		Type: System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _InterpolationFunc
		Type: System.Func`4<Keyframe,Keyframe,System.Single,Value>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Create:
		Accessibility: Family
		Return Type: T
		File Offset 0x00E38710
		Ram Offset 0x180e39310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: System.Func`4<K, K, System.Single, V>
			Default Value: 
	Method: GetValue:
		Accessibility: Public
		Return Type: Value
		File Offset 0x01B51010
		Ram Offset 0x181b51c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: wrapMode
			Type: ProjectM.StunDebug.CurveWrapMode
			Default Value: 
	Method: AddKeyframe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01B4FA70
		Ram Offset 0x181b50670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: frame
			Type: Keyframe
			Default Value: 
	Method: InsertKeyframe:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01B51E40
		Ram Offset 0x181b52a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frame
			Type: ProjectM.StunDebug.KeyframeItem`1<Keyframe>
			Default Value: 
	Method: GetKeyframe:
		Accessibility: Public
		Return Type: ProjectM.StunDebug.KeyframeItem`1<Keyframe>
		File Offset 0x01B50290
		Ram Offset 0x181b50e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetKeyframes:
		Accessibility: Public
		Return Type: ProjectM.StunDebug.KeyframeItem`1<Keyframe>[]
		File Offset 0x01B502D0
		Ram Offset 0x181b50ed0
		Virtual Method Slot: 65535

	Method: GetNumKeyframes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01B50C40
		Ram Offset 0x181b51840
		Virtual Method Slot: 65535

	Method: RemoveKeyframesInFuture:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01B52220
		Ram Offset 0x181b52e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentTime
			Type: System.Single
			Default Value: 
	Method: RemoveKeyframesInPast:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01B52450
		Ram Offset 0x181b53050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentTime
			Type: System.Single
			Default Value: 
	Method: GetNextKeyTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01B505B0
		Ram Offset 0x181b511b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: GetNextValue:
		Accessibility: Public
		Return Type: Value
		File Offset 0x01B50710
		Ram Offset 0x181b51310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: GetCurrentKeyframeTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01B4FD30
		Ram Offset 0x181b50930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: HasFuture:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01B51620
		Ram Offset 0x181b52220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: HasNewValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01B51830
		Ram Offset 0x181b52430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prevTime
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: currentTime
			Type: System.Single
			Default Value: 
	Method: CopyFrom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01B4FCB0
		Ram Offset 0x181b508b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeline
			Type: ProjectM.StunDebug.Curve`2<Keyframe, Value>
			Default Value: 
	Method: SetKeyframes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01B52610
		Ram Offset 0x181b53210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frames
			Type: ProjectM.StunDebug.KeyframeItem`1<Keyframe>[]
			Default Value: 
	Method: SetKeyframes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01B52610
		Ram Offset 0x181b53210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frames
			Type: System.Collections.Generic.IEnumerable`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>>
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01B52680
		Ram Offset 0x181b53280
		Virtual Method Slot: 65535
