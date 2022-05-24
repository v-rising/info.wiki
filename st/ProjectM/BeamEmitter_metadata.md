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
		File Offset 0x0479C400
		Ram Offset 0x18479d000
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0479C810
		Ram Offset 0x18479d410
		Virtual Method Slot: 65535

	Method: UpdateBeam:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0479CD90
		Ram Offset 0x18479d990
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
		File Offset 0x0479C510
		Ram Offset 0x18479d110
		Virtual Method Slot: 65535

	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D735C0
		Ram Offset 0x181d741c0
		Virtual Method Slot: 65535

	Method: Stop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479CC80
		Ram Offset 0x18479d880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clearParticles
			Type: System.Boolean
			Default Value: 
	Method: IsPlaying:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB6D80
		Ram Offset 0x180db7980
		Virtual Method Slot: 65535

	Method: IsAlive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0479C6E0
		Ram Offset 0x18479d2e0
		Virtual Method Slot: 65535

	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0479CBE0
		Ram Offset 0x18479d7e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479D250
		Ram Offset 0x18479de50
		Virtual Method Slot: 65535
