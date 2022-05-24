Type: BakedTerrain


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	System.Boolean get_TriggerSurfaceRefresh()
		System.Boolean _TriggerSurfaceRefresh = this._TriggerSurfaceRefresh
		return _TriggerSurfaceRefresh



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	System.Void set_TriggerSurfaceRefresh(System.Boolean value)
		this._TriggerSurfaceRefresh = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	System.Void OnEnable()
		ulong local1 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode == False)
		    ProjectM.Terrain.TerrainTileMapData rawTerrain = this.RawTerrain
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(rawTerrain, local5) //(Object x, Object y)

		    if (boolean == False)
		        ulong local7 = 0

		        ProjectM.WorldUtility.CleanUpPhysicsGarbage()
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	System.Void OnDisable()
		ProjectM.Terrain.SurfaceTextureManager _SurfaceTextureManager = this._SurfaceTextureManager
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SurfaceTextureManager, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Terrain.SurfaceTextureManager _SurfaceTextureManager2 = this._SurfaceTextureManager
		    ProjectM.Terrain.TerrainChunk _ChunkCoordinate = this._ChunkCoordinate

		    _SurfaceTextureManager2.Deallocate(_ChunkCoordinate, True) //(TerrainChunk terrainChunk, Boolean applyGlobalIndexMap)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	static System.Void ReapplyBakedDataSelectable(ProjectM.Terrain.BakedTerrain bakedTerrain)
		ulong local2 = 0

		UnityEngine.Transform transform = bakedTerrain.transform

		System.Collections.IEnumerator enumerator = transform.GetEnumerator()

		if (enumerator != 0)

		    if (local2 < local10)
		        local2 += local2
		        local2 += 1
		    endif
            
		      = enumerator.

		    if (enumerator != 0)
                goto INSN_181802ABC
            endif
		     += Transform
		    enumerator += constant12

		    INSN_181802ABC:
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local13 = 0

		    if (enumerator == 0)
                goto INSN_181802B53
            endif

		    ProjectM.Terrain.BakedTerrain.<ReapplyBakedDataSelectable>g__RecursiveApplyHideFlags|11_0()
		endwhile
        
		goto INSN_181802B5B
        

		if (local2 == 0)
            goto INSN_181802B3E
        endif

		INSN_181802B3E:

		if (local15 != 0)
            goto INSN_181802B61
        endif
		return

		INSN_181802B53:

		INSN_181802B5B:
		throw new System.NullReferenceException()

		INSN_181802B61:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	static System.Void FillTexture(System.Int32[] values, Unity.Collections.NativeArray`1<UnityEngine.Color32> colors, System.Int32 xSize, System.Int32 ySize, ProjectM.Terrain.OrthogonalRotation rotation)
		ulong local5 = 0
		ulong local6 = 0

		if (values != 0)
		    System.Int32 length = values.Length

		    ..ctor(length) //(T value)
		endif
        
		System.Boolean local8 = local5 == 

		if (local5 == local8)
            goto INSN_181802840
        endif
		System.Int32 length2 = values.Length

		if (local6 >= length2)
            goto INSN_1818027F6
        endif
		local6 += 1
		System.Int32 int32 = values[local6]
		local6.m_value = int32
		local6 += 4

		INSN_1818027F6:

		Unity.Jobs.IJobExtensions.Run<ProjectM.Shared.RotateArrayJob`1<UnityEngine.Color32>>()

		INSN_181802840:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.Terrain.TerrainTileMapData rawTerrain = this.RawTerrain
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(rawTerrain, local7) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.Boolean boolean2 = ProjectM.Terrain.TerrainAuthoringUtility.TryGetChunkConfig(gameObject, local4, local4) //(GameObject bakedTerrain, ChunkSceneId& chunkId, OrthogonalRotation& rotation)

		    if (boolean2 != False)

		        UnityEngine.GameObject gameObject2 = base.gameObject
		        ProjectM.Terrain.TerrainTileMapData rawTerrain2 = this.RawTerrain

		        ProjectM.Terrain.TerrainConversion.AttachEssentials()
		    else

		        System.String string = System.String.Format("Something is wrong? Couldn't get valud ChunkConfig from BakedTerrain. ChunkId: {0}, Rotation: {1}", local4, local18) //(String format, Object arg0, Object arg1)
		    else
		    endif
            

		    UnityEngine.Debug.LogError("Missing TileMap from Terrain") //(Object message)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	UnityEngine.Vector3 GetChunkConversionLowerBoundWorldOffset()

		UnityEngine.Transform transform = il2cppMethodInfo.transform

		UnityEngine.Vector3 vector3 = .TransformPoint()
		System.Single single = vector3.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	static System.Void TriggerDirtyChange(ProjectM.Terrain.TerrainTileMapData prefab)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	System.Void OnAfterDuplicate()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	System.Void OnAfterSceneDuplicate()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	System.Void .ctor()
		this.CurrentTerrainVersion = 4294967295

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrain
	static System.Void <ReapplyBakedDataSelectable>g__RecursiveApplyHideFlags|11_0(UnityEngine.Transform obj, UnityEngine.HideFlags flags)
		System.Int32 local3 = flags.value__

		if (constant1 == 0)
		endif
        
		ulong local4 = 0

		UnityEngine.GameObject gameObject = obj.gameObject

		gameObject.set_hideFlags()

		System.Collections.IEnumerator enumerator = obj.GetEnumerator()

		if (enumerator != 0)

		    if (local4 < local11)
		        local4 += local4
		        local4 += 1
		    endif
            
		      = enumerator.

		    if (enumerator != 0)
                goto INSN_181802CBC
            endif
		     += Transform
		    enumerator += constant12

		    INSN_181802CBC:
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local14 = 0

		    if (enumerator == 0)
                goto INSN_181802D53
            endif

		    ProjectM.Terrain.BakedTerrain.<ReapplyBakedDataSelectable>g__RecursiveApplyHideFlags|11_0()
		endwhile
        
		goto INSN_181802D5B
        

		if (local4 == 0)
            goto INSN_181802D3E
        endif

		INSN_181802D3E:

		if (local16 != 0)
            goto INSN_181802D61
        endif
		return

		INSN_181802D53:

		INSN_181802D5B:
		throw new System.NullReferenceException()

		INSN_181802D61:


