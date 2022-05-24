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
		File Offset 0x02658B10
		Ram Offset 0x182659d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: System.Func`4<K, K, System.Single, V>
			Default Value: 
	Method: GetValue:
		Accessibility: Public
		Return Type: Value
		File Offset 0x034DC6B0
		Ram Offset 0x1834dd8b0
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
		File Offset 0x034DB110
		Ram Offset 0x1834dc310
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
		File Offset 0x034DD4E0
		Ram Offset 0x1834de6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frame
			Type: ProjectM.StunDebug.KeyframeItem`1<Keyframe>
			Default Value: 
	Method: GetKeyframe:
		Accessibility: Public
		Return Type: ProjectM.StunDebug.KeyframeItem`1<Keyframe>
		File Offset 0x034DB930
		Ram Offset 0x1834dcb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetKeyframes:
		Accessibility: Public
		Return Type: ProjectM.StunDebug.KeyframeItem`1<Keyframe>[]
		File Offset 0x034DB970
		Ram Offset 0x1834dcb70
		Virtual Method Slot: 65535

	Method: GetNumKeyframes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x034DC2E0
		Ram Offset 0x1834dd4e0
		Virtual Method Slot: 65535

	Method: RemoveKeyframesInFuture:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034DD8C0
		Ram Offset 0x1834deac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentTime
			Type: System.Single
			Default Value: 
	Method: RemoveKeyframesInPast:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034DDAF0
		Ram Offset 0x1834decf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentTime
			Type: System.Single
			Default Value: 
	Method: GetNextKeyTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x034DBC50
		Ram Offset 0x1834dce50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: GetNextValue:
		Accessibility: Public
		Return Type: Value
		File Offset 0x034DBDB0
		Ram Offset 0x1834dcfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: GetCurrentKeyframeTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x034DB3D0
		Ram Offset 0x1834dc5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: HasFuture:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x034DCCC0
		Ram Offset 0x1834ddec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: HasNewValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x034DCED0
		Ram Offset 0x1834de0d0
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
		File Offset 0x034DB350
		Ram Offset 0x1834dc550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeline
			Type: ProjectM.StunDebug.Curve`2<Keyframe, Value>
			Default Value: 
	Method: SetKeyframes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034DDCB0
		Ram Offset 0x1834deeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frames
			Type: ProjectM.StunDebug.KeyframeItem`1<Keyframe>[]
			Default Value: 
	Method: SetKeyframes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034DDCB0
		Ram Offset 0x1834deeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frames
			Type: System.Collections.Generic.IEnumerable`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>>
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x034DDD20
		Ram Offset 0x1834def20
		Virtual Method Slot: 65535
