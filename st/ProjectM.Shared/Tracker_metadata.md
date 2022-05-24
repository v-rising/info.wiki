Type: ProjectM.StunDebug.Tracker:
	Base Class: 
		System.Object

	Interfaces:

	Field: _TrackedValues
		Type: System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearFloatCurve>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _TrackedPositions
		Type: System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearVector3Curve>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RemoveList
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FDCF10
		Ram Offset 0x180fddb10
		Virtual Method Slot: 65535

	Method: TrackValue:
		Accessibility: Public
		Return Type: ProjectM.StunDebug.LinearFloatCurve
		File Offset 0x00FDCDD0
		Ram Offset 0x180fdd9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: time
			Type: System.Single
			Default Value: 
	Method: TrackPosition:
		Accessibility: Public
		Return Type: ProjectM.StunDebug.LinearVector3Curve
		File Offset 0x00FDCC70
		Ram Offset 0x180fdd870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: time
			Type: System.Single
			Default Value: 
	Method: CheckInactiveValues:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00FDC740
		Ram Offset 0x180fdd340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: drawComponent
			Type: ProjectM.StunDebug.DebugDrawComponent
			Default Value: 