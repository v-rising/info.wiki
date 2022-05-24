Type: ProjectM.Presentation.Trails.TrailEmitter:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: _TrailSystemID
		Type: ProjectM.Presentation.Trails.TrailSystemID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Interpolate
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: InterpolateRotation
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Field: MinMoveDistance
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: StartColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Lifetime
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Width
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: FadeOutTime
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Type
		Type: ProjectM.Presentation.Trails.MeshType
		Offset in Defining Type: 0x44
		Has Default: False

	Field: UVModeX
		Type: ProjectM.Presentation.Trails.UVMode
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ColorOverLifetime
		Type: UnityEngine.Gradient
		Offset in Defining Type: 0x50
		Has Default: False

	Field: SizeOverLifetime
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x58
		Has Default: False

	Field: OffsetXOverLifetime
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x60
		Has Default: False

	Field: OffsetYOverLifetime
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x68
		Has Default: False

	Field: OffsetZOverLifetime
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x70
		Has Default: False

	Field: TilesU
		Type: System.Int32
		Offset in Defining Type: 0x78
		Has Default: False

	Field: TilesV
		Type: System.Int32
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: CyclesPerSecond
		Type: System.Single
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _LastEmittedPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _LastEmittedRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: _IsPlaying
		Type: System.Boolean
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: _IsStopping
		Type: System.Boolean
		Offset in Defining Type: 0xAD
		Has Default: False

	Field: _TimeStopped
		Type: System.Nullable`1<System.Single>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _OldPos
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _OlderPos
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: _Transform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0xD0
		Has Default: False

	Method: CubicInterpolate:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x02C38DE0
		Ram Offset 0x182c39fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: y0
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: y1
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: y2
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: y3
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: mu
			Type: System.Single
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C38CB0
		Ram Offset 0x182c39eb0
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C390A0
		Ram Offset 0x182c3a2a0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C39C90
		Ram Offset 0x182c3ae90
		Virtual Method Slot: 65535

	Method: GetEmitterData:
		Accessibility: Private
		Return Type: ProjectM.Presentation.Trails.EmitterData
		File Offset 0x02C38E40
		Ram Offset 0x182c3a040
		Virtual Method Slot: 65535

	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C39700
		Ram Offset 0x182c3a900
		Virtual Method Slot: 65535

	Method: Stop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C39A20
		Ram Offset 0x182c3ac20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clearParticles
			Type: System.Boolean
			Default Value: 
	Method: IsPlaying:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C39090
		Ram Offset 0x182c3a290
		Virtual Method Slot: 65535

	Method: IsAlive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C39020
		Ram Offset 0x182c3a220
		Virtual Method Slot: 65535

	Method: ParticlesAlive:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02C395D0
		Ram Offset 0x182c3a7d0
		Virtual Method Slot: 65535

	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C391F0
		Ram Offset 0x182c3a3f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C3A490
		Ram Offset 0x182c3b690
		Virtual Method Slot: 65535
