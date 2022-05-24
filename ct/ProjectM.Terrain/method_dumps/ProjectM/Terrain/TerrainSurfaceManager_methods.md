Type: TerrainSurfaceManager


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainSurfaceManager
	Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkSurfaceData> GetSurfaceDefinitions()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainSurfaceManager
	System.Void Initialize(SurfacePalette surfacePalette)
		ulong local2 = 0
		throw new System.MissingMethodException()

		if (surfacePalette != 0)
		    ProjectM.Terrain.ChunkSurface[] surfaces = surfacePalette.Surfaces
		    System.Int32 length = surfaces.Length
		else
		    ulong local6 = 0
		endif
        
		ProjectM.Terrain.ChunkSurface[] local7 = new ProjectM.Terrain.ChunkSurface[local6]
		this._ChunkSurfaces = local7
		ulong local8 = 0

		..ctor()
		ulong local11 = 0
		this._SurfaceDatas = local8

		if (local6 <= 0)
            goto INSN_182A2E36E
        endif
		ProjectM.Terrain.ChunkSurface[] surfaces2 = surfacePalette.Surfaces
		ProjectM.Terrain.ChunkSurface chunkSurface = surfaces2[local11]
		ulong local15 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(chunkSurface, local15) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Color debugColor = chunkSurface.DebugColor

		    if (chunkSurface.UseFootsteps != boolean)
		        System.Int32 footstepSoundID = chunkSurface.FootstepSoundID

		        chunkSurface..ctor(footstepSoundID) //(T value)
		    else
		        ulong local20 = 0
		    endif
            
		    System.String name = chunkSurface.Name

		    chunkSurface..ctor(name) //(String source)
		else

		    UnityEngine.Color magenta = UnityEngine.Color.magenta
		    ulong local28 = 0

		    ..ctor("INVALID SURFACE") //(String source)
		endif
        
		System.Int64 local32 = local11 * 92
		local32.m_value = local25
		local32. = 0
		local32. = 0
		local32. = 0
		local32. = 0
		local32. = local28
		throw new System.IndexOutOfRangeException()
		local11 += 1
		endwhile
    
		goto INSN_182A2E416
    

		INSN_182A2E36E:

		System.Boolean boolean2 = ProjectM.Terrain.SurfaceTextureManager.TryFindSingleton()

		if (boolean2 != False)
        goto INSN_182A2E3D1
    endif

		Unity.Entities.World world = chunkSurface.World
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("Failed to find SurfaceTextureManager when starting up UpdateSurfaceTextureSystem in world ", Name) //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_182A2E3D1:

		string.UpdateGlobalShaderVariables(surfacePalette) //(SurfacePalette surfacePalette)
		return

		INSN_182A2E416:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainSurfaceManager
	ProjectM.Terrain.ChunkSurface[] GetSurfacesByType()
		ProjectM.Terrain.ChunkSurface[] _ChunkSurfaces = this._ChunkSurfaces
		return _ChunkSurfaces



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainSurfaceManager
	System.Void OnCreate()
		ulong local1 = 0
		ProjectM.Terrain.ChunkSurface[] local2 = new ProjectM.Terrain.ChunkSurface[local1]
		this._ChunkSurfaces = local2
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 1 = 1
		System.Int32 4 = 4

		..ctor(local4, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._SurfaceDatas = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainSurfaceManager
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainSurfaceManager
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainSurfaceManager
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainSurfaceManager
	System.Void OnCreateForCompiler()

		base..ctor()
		return


