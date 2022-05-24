Type: ShowTileCollisionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem
	System.Void OnCreateDrawGridSystem()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.EntityQuery drawQuery = .GetDrawQuery()
		this._DrawQuery = constant13
		this. = 1
		ProjectM.TileShaderSettings default = ProjectM.TileShaderSettings.Default
		this. = default
		  = .
		this. = 
		  = .
		this. = constant20
		this. = local5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem
	System.Void OnUpdateDrawGridSystem()
		ProjectM.Terrain.TerrainManager local1 = this._TerrainManager
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Terrain.TerrainChunkLookup local4 = .GetChunksAsync()
		ulong local5 = 0

		Unity.Jobs.JobHandle local7 = .Dependency
		ulong local8 = 0

		[instruction error - managed method being called is null]
		ulong local10 = 0

		base.set_Dependency()
		ulong local12 = 0
		ulong local13 = 0
		System.Int64 local14 = 1
		ulong local15 = 0

		Unity.Entities.World local16 = ProjectM.WorldUtility.FindWorld("Client_0", local14) //(String name, Boolean includeInactive)

		if (local16 != 0)

		    ProjectM.MouseWorldPositionSystem local17 = local16.GetExistingSystem<ProjectM.MouseWorldPositionSystem>()
		    System.Int64 local18 = 1
		    System.Single local19 = local17.MouseWorldPositionPlayerPlane.z
		else
		endif
        
		System.Int64 local20 = 1

		..ctor()

		ProjectM.DrawTileGridJob`1<TShowTileGrid> local22 = .CreateDrawGridJob()
		System.Int64 local23 = 1



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem
	static System.Collections.Generic.IEnumerable`1<System.Enum> GetFlags(System.Enum input)
		ProjectM.ShowTileCollisionSystem/<GetFlags>d__5 enumeratorInstance = new ProjectM.ShowTileCollisionSystem/<GetFlags>d__5()
		System.Int32 -2 = 4294967294

		enumeratorInstance..ctor(-2) //(Int32 <>1__state)
		enumeratorInstance.<>3__input = input
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem
	System.Void OnCreateForCompiler()

		base.OnCreateForCompiler()
		return


