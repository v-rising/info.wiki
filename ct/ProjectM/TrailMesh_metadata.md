Type: ProjectM.Presentation.Trails.TrailMesh:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Static Field: Native
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Mesh
		Type: UnityEngine.Mesh
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Vertices
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Normals
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UV
		Type: UnityEngine.Vector2[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _UV2
		Type: UnityEngine.Vector2[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Color
		Type: UnityEngine.Color32[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Quads
		Type: System.Int32[]
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _MaxParticleCount
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _MeshType
		Type: ProjectM.Presentation.Trails.MeshType
		Offset in Defining Type: 0x54
		Has Default: False

	Field: _MadeQuads
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Method: INTERNAL_CopyUV:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C3AAA0
		Ram Offset 0x182c3bca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uvRect
			Type: ProjectM.Presentation.Trails.UVRect
			Default Value: 
		Parameter 1:
			Name: particleCount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: uvBuffer
			Type: System.IntPtr
			Default Value: 
	Method: INTERNAL_CopyColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C3A860
		Ram Offset 0x182c3ba60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ringBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: startIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: ringBufferSize
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: particleCount
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: colorBuffer
			Type: System.IntPtr
			Default Value: 
	Method: INTERNAL_CopyVertex:
		Accessibility: Public
		Return Type: UnityEngine.Bounds
		File Offset 0x02C3AC30
		Ram Offset 0x182c3be30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ringBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: startIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: ringBufferSize
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: particleCount
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: maxParticleCount
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: vertexBuffer
			Type: System.IntPtr
			Default Value: 
	Method: INTERNAL_CopyVertexFaceCamera:
		Accessibility: Public
		Return Type: UnityEngine.Bounds
		File Offset 0x02C3AB40
		Ram Offset 0x182c3bd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ringBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: startIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: ringBufferSize
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: particleCount
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: maxParticleCount
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: vertexBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 6:
			Name: uvBuffer
			Type: System.IntPtr
			Default Value: 
	Method: INTERNAL_CopyUVFaceCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C3A910
		Ram Offset 0x182c3bb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uvRect
			Type: ProjectM.Presentation.Trails.UVRect
			Default Value: 
		Parameter 1:
			Name: particleCount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: uvBuffer
			Type: System.IntPtr
			Default Value: 
	Method: INTERNAL_CopyUVLifetimeFaceCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C3A9B0
		Ram Offset 0x182c3bbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particleBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: startIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: ringBufferSize
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: particleCount
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: uvRect
			Type: ProjectM.Presentation.Trails.UVRect
			Default Value: 
		Parameter 5:
			Name: lifetime
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: uvBuffer
			Type: System.IntPtr
			Default Value: 
	Method: INTERNAL_CopyColorFaceCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C3A7B0
		Ram Offset 0x182c3b9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ringBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: startIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: ringBufferSize
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: particleCount
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: colorBuffer
			Type: System.IntPtr
			Default Value: 
	Method: INTERNAL_CopyColorFaceCamera2:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C3A700
		Ram Offset 0x182c3b900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particleBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: startIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: ringBufferSize
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: particleCount
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: colorBuffer
			Type: System.IntPtr
			Default Value: 
	Method: get_MaxParticleCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C76BB0
		Ram Offset 0x180c77db0
		Virtual Method Slot: 65535

	Method: get_MeshType:
		Accessibility: Public
		Return Type: ProjectM.Presentation.Trails.MeshType
		File Offset 0x00C76BA0
		Ram Offset 0x180c77da0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C3AD20
		Ram Offset 0x182c3bf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particleCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: meshType
			Type: ProjectM.Presentation.Trails.MeshType
			Default Value: 
	Method: CalculateUVRect:
		Accessibility: Private
		Return Type: ProjectM.Presentation.Trails.UVRect
		File Offset 0x02C3A5B0
		Ram Offset 0x182c3b7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: age
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: cyclesPerSecond
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: tilesU
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: tilesV
			Type: System.Int32
			Default Value: 
	Method: ResetIndices:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C3AF90
		Ram Offset 0x182c3c190
		Virtual Method Slot: 65535

	Method: UpdateMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C3AFA0
		Ram Offset 0x182c3c1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: timeStarted
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: particles
			Type: ProjectM.Presentation.Trails.ParticleArrayData
			Default Value: 
		Parameter 3:
			Name: emitterData
			Type: ProjectM.Presentation.Trails.EmitterData
			Default Value: 
	Method: UpdateTrailFaceCameraMesh:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C3BC70
		Ram Offset 0x182c3ce70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: particles
			Type: ProjectM.Presentation.Trails.ParticleArrayData
			Default Value: 
		Parameter 2:
			Name: uvMode
			Type: ProjectM.Presentation.Trails.UVMode
			Default Value: 
		Parameter 3:
			Name: uvRect
			Type: ProjectM.Presentation.Trails.UVRect
			Default Value: 
		Parameter 4:
			Name: lifetime
			Type: System.Single
			Default Value: 
	Method: UpdateTrailFaceCameraMeshNative:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C3B2A0
		Ram Offset 0x182c3c4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: particles
			Type: ProjectM.Presentation.Trails.ParticleArrayData
			Default Value: 
		Parameter 2:
			Name: uvMode
			Type: ProjectM.Presentation.Trails.UVMode
			Default Value: 
		Parameter 3:
			Name: uvRect
			Type: ProjectM.Presentation.Trails.UVRect
			Default Value: 
		Parameter 4:
			Name: lifetime
			Type: System.Single
			Default Value: 
	Method: UpdateTrailMesh:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C3CF90
		Ram Offset 0x182c3e190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: particles
			Type: ProjectM.Presentation.Trails.ParticleArrayData
			Default Value: 
		Parameter 2:
			Name: uvMode
			Type: ProjectM.Presentation.Trails.UVMode
			Default Value: 
		Parameter 3:
			Name: uvRect
			Type: ProjectM.Presentation.Trails.UVRect
			Default Value: 
		Parameter 4:
			Name: lifetime
			Type: System.Single
			Default Value: 
	Method: UpdateTrailMeshNative:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C3C6A0
		Ram Offset 0x182c3d8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: particles
			Type: ProjectM.Presentation.Trails.ParticleArrayData
			Default Value: 
		Parameter 2:
			Name: uvMode
			Type: ProjectM.Presentation.Trails.UVMode
			Default Value: 
		Parameter 3:
			Name: uvRect
			Type: ProjectM.Presentation.Trails.UVRect
			Default Value: 
		Parameter 4:
			Name: lifetime
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535
