Type: ProjectM.Presentation.Trails.BeamEmitter:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: _ParticleSystemID
		Type: ProjectM.Presentation.Trails.TrailSystemID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _IsPlaying
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: StartPos
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x24
		Has Default: False

	Field: EndPos
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Interpolate
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: MinMoveDistance
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: XCurve
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x48
		Has Default: False

	Field: YCurve
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ZCurve
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x58
		Has Default: False

	Field: StartColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x60
		Has Default: False

	Field: Lifetime
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Width
		Type: System.Single
		Offset in Defining Type: 0x74
		Has Default: False

	Field: Type
		Type: ProjectM.Presentation.Trails.MeshType
		Offset in Defining Type: 0x78
		Has Default: False

	Field: UVModeX
		Type: ProjectM.Presentation.Trails.UVMode
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: ColorOverLifetime
		Type: UnityEngine.Gradient
		Offset in Defining Type: 0x80
		Has Default: False

	Field: SizeOverLifetime
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x88
		Has Default: False

	Field: TilesU
		Type: System.Int32
		Offset in Defining Type: 0x90
		Has Default: False

	Field: TilesV
		Type: System.Int32
		Offset in Defining Type: 0x94
		Has Default: False

	Field: CyclesPerSecond
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Field: Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD8B30
		Ram Offset 0x181dd9d30
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD8F40
		Ram Offset 0x181dda140
		Virtual Method Slot: 65535

	Method: UpdateBeam:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD94D0
		Ram Offset 0x181dda6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startPos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: endPos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: upVector
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: startTime
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: minMoveDistance
			Type: System.Single
			Default Value: 
	Method: GetEmitterData:
		Accessibility: Private
		Return Type: ProjectM.Presentation.Trails.EmitterData
		File Offset 0x01DD8C40
		Ram Offset 0x181dd9e40
		Virtual Method Slot: 65535

	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD93B0
		Ram Offset 0x181dda5b0
		Virtual Method Slot: 65535

	Method: Stop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD93C0
		Ram Offset 0x181dda5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clearParticles
			Type: System.Boolean
			Default Value: 
	Method: IsPlaying:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C81A50
		Ram Offset 0x180c82c50
		Virtual Method Slot: 65535

	Method: IsAlive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01DD8E10
		Ram Offset 0x181dda010
		Virtual Method Slot: 65535

	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD9310
		Ram Offset 0x181dda510
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD9990
		Ram Offset 0x181ddab90
		Virtual Method Slot: 65535
