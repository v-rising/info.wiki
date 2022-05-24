Type: ProjectM.Terrain.SubSceneHaxxing:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetScenePath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02A256A0
		Ram Offset 0x182a268a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sceneGUID
			Type: System.String
			Default Value: 
	Method: TryLoadSubScenePreview:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A256D0
		Ram Offset 0x182a268d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: subSceneGUID
			Type: ProjectM.Terrain.SubSceneGUID
			Default Value: 
		Parameter 2:
			Name: chunkPosition
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 3:
			Name: rotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
		Parameter 4:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryLoadSubScene:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A256E0
		Ram Offset 0x182a268e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: subSceneGUID
			Type: ProjectM.Terrain.SubSceneGUID
			Default Value: 
		Parameter 2:
			Name: postLoadCommandBuffer
			Type: Unity.Entities.PostLoadCommandBuffer
			Default Value: 
		Parameter 3:
			Name: sceneEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryLoadSubSceneMetadata:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01B2DC80
		Ram Offset 0x181b2ee80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: subSceneGUID
			Type: ProjectM.Terrain.SubSceneGUID
			Default Value: 
		Parameter 2:
			Name: sceneEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryOpenSubSceneForEditing:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sceneGUID
			Type: System.String
			Default Value: 
	Method: CloseSubSceneAndAskIfUserWantsToSave:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadedScene
			Type: UnityEngine.SceneManagement.Scene
			Default Value: 
	Method: CloseSceneWithoutSaving:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadedScene
			Type: UnityEngine.SceneManagement.Scene
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
