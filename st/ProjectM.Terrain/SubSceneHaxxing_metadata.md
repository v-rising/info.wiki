Type: ProjectM.Terrain.SubSceneHaxxing:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetScenePath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01114200
		Ram Offset 0x181114e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sceneGUID
			Type: System.String
			Default Value: 
	Method: TryLoadSubScenePreview:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01114230
		Ram Offset 0x181114e30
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
		File Offset 0x01114240
		Ram Offset 0x181114e40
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
		File Offset 0x00651A30
		Ram Offset 0x180652630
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
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sceneGUID
			Type: System.String
			Default Value: 
	Method: CloseSubSceneAndAskIfUserWantsToSave:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadedScene
			Type: UnityEngine.SceneManagement.Scene
			Default Value: 
	Method: CloseSceneWithoutSaving:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadedScene
			Type: UnityEngine.SceneManagement.Scene
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
