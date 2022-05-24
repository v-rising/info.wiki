Type: ProjectM.Presentation.Trails.TrailSystemManager:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Presentation.Trails.TrailSystemManager/MeshKey
		ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem

	Static Field: TRAIL_STEPS
		Type: System.Int32[]
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: DEFAULT_MAX_PARTICLES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2000

	Static Field: <Instance>k__BackingField
		Type: ProjectM.Presentation.Trails.TrailSystemManager
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _MeshPool
		Type: ProjectM.Presentation.Trails.GameObjectPool`1<ProjectM.Presentation.Trails.TrailSystemManager/MeshKey>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _IdCounter
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _FreeSystems
		Type: System.Collections.Generic.List`1<ProjectM.Presentation.Trails.StunParticleSystem>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ActiveTrailSystems
		Type: ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ParticleMeshParent
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ToRemove
		Type: System.Collections.Generic.Stack`1<ProjectM.Presentation.Trails.TrailSystemID>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_Instance:
		Accessibility: Public
		Return Type: ProjectM.Presentation.Trails.TrailSystemManager
		File Offset 0x04781130
		Ram Offset 0x184781d30
		Virtual Method Slot: 65535

	Method: set_Instance:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04781190
		Ram Offset 0x184781d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Presentation.Trails.TrailSystemManager
			Default Value: 
	Method: get_ActiveParticleSystemsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x047810E0
		Ram Offset 0x184781ce0
		Virtual Method Slot: 65535

	Method: get_FreeParticleSystemsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

	Method: get_FreeParticleMeshesCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

	Method: get_ActiveParticleMeshes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

	Method: get_ParticleMeshFails:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0477FB90
		Ram Offset 0x184780790
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0477F4B0
		Ram Offset 0x1847800b0
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0477FCE0
		Ram Offset 0x1847808e0
		Virtual Method Slot: 65535

	Method: OnApplicationFocus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0477FDC0
		Ram Offset 0x1847809c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: focus
			Type: System.Boolean
			Default Value: 
	Method: RequestTrailSystem:
		Accessibility: Public
		Return Type: ProjectM.Presentation.Trails.TrailSystemID
		File Offset 0x04780240
		Ram Offset 0x184780e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: emitterData
			Type: ProjectM.Presentation.Trails.EmitterData
			Default Value: 
		Parameter 1:
			Name: maxParticleCount
			Type: System.Int32
			Default Value: 2000
	Method: ValidId:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x007C5FE0
		Ram Offset 0x1807c6be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.Presentation.Trails.TrailSystemID
			Default Value: 
	Method: GetParticleSystem:
		Accessibility: Public
		Return Type: ProjectM.Presentation.Trails.StunParticleSystem
		File Offset 0x0477FA10
		Ram Offset 0x184780610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.Presentation.Trails.TrailSystemID
			Default Value: 
	Method: SetEmitterData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04780620
		Ram Offset 0x184781220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.Presentation.Trails.TrailSystemID
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Presentation.Trails.EmitterData
			Default Value: 
	Method: ReturnParticleSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04780520
		Ram Offset 0x184781120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.Presentation.Trails.TrailSystemID
			Default Value: 
		Parameter 1:
			Name: clearParticles
			Type: System.Boolean
			Default Value: False
	Method: ParticleCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.Presentation.Trails.TrailSystemID
			Default Value: 
	Method: UpdateTrailSystems:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04780C10
		Ram Offset 0x184781810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: UpdateParticleSystem:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04780740
		Ram Offset 0x184781340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: instance
			Type: ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem
			Default Value: 
	Method: UpdateTrailMeshes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04780B50
		Ram Offset 0x184781750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: UpdateTrailMesh:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04780780
		Ram Offset 0x184781380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: instance
			Type: ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem
			Default Value: 
	Method: CalculateVerticesNeeded:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0477F670
		Ram Offset 0x184780270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particleCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: meshType
			Type: ProjectM.Presentation.Trails.MeshType
			Default Value: 
	Method: GetVertexStep:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0477FAC0
		Ram Offset 0x1847806c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particles
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: meshType
			Type: ProjectM.Presentation.Trails.MeshType
			Default Value: 
	Method: FreeTrailMesh:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0477F850
		Ram Offset 0x184780450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mesh
			Type: ProjectM.Presentation.Trails.TrailMesh
			Default Value: 
	Method: GetFreeTrailMesh:
		Accessibility: Private
		Return Type: ProjectM.Presentation.Trails.TrailMesh
		File Offset 0x0477F8F0
		Ram Offset 0x1847804f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particles
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: meshType
			Type: ProjectM.Presentation.Trails.MeshType
			Default Value: 
	Method: CreateNewTrailMesh:
		Accessibility: Private
		Return Type: UnityEngine.GameObject
		File Offset 0x0477F6A0
		Ram Offset 0x1847802a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meshInfo
			Type: ProjectM.Presentation.Trails.TrailSystemManager/MeshKey
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04781020
		Ram Offset 0x184781c20
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04780FA0
		Ram Offset 0x184781ba0
		Virtual Method Slot: 65535
