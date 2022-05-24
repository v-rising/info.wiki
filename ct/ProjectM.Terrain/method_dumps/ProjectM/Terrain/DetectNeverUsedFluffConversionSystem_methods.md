Type: DetectNeverUsedFluffConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.DetectNeverUsedFluffConversionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		Unity.Entities.World world = base.World

		ProjectM.GameObjectLookupConversionSystem existingSystem = world.GetExistingSystem<ProjectM.GameObjectLookupConversionSystem>()
		UnityEngine.GameObject terrain = existingSystem.Terrain
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(terrain, local8) //(Object x, Object y)

		if (boolean == False)

		    ProjectM.TimerLogger timerLogger = ProjectM.TimerLogger.Timer()
		    ulong local13 = 0

		    ..ctor()

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager
		    System.Int64 local19 = 3
		    Unity.Entities.ComponentType[] local20 = new Unity.Entities.ComponentType[3]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TileSurfaceFluffTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    local20[0] = componentType

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'TileData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		    local20[1] = componentType2

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'LocalToWorld' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		    local20[2] = componentType3

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		    UnityEngine.GameObject terrain2 = existingSystem.Terrain

		    Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity(terrain2) //(Object uobject)

		    Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager

		    Unity.Transforms.LocalToWorld componentData = .GetComponentData<Unity.Transforms.LocalToWorld>()
		      = componentData.
		      = componentData.
		      = componentData.
		    ulong local44 = 0

		    ProjectM.TilePosition tilePosition = ProjectM.TilePosition.GetTilePosition()
		    ProjectM.Tiles.TileRotation tileRotation = tilePosition.TileRotation
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    Unity.Collections.NativeArray`1<ProjectM.TileData> nativeArray2 = .ToComponentDataArray<ProjectM.TileData>()

		    Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> nativeArray3 = .ToComponentDataArray<Unity.Transforms.LocalToWorld>()
		    ulong local59 = 0

		    [instruction error - managed method being called is null]

		    while (local2 < )

		        ProjectM.TileBlob value = .Value
		        System.Single single = value.PivotSettings.CustomPivotPoint.y

		        ProjectM.TileBlob value2 = .Value

		        ProjectM.TilePosition tilePosition2 = ProjectM.TilePosition.GetTilePosition()
		        ProjectM.Tiles.TileRotation tileRotation2 = tilePosition2.TileRotation
		         -= constant76
		         -= constant75

		        ProjectM.BoundsMinMax boundsMinMax = .Rotate()

		        ProjectM.BoundsMinMax boundsMinMax2 = .Offset()

		        ProjectM.BoundsMinMax boundsMinMax3 = ProjectM.BoundsMinMax.Intersection(local1, local59) //(BoundsMinMax bounds1, BoundsMinMax bounds2)

		        ProjectM.TileBlob value3 = .Value

		        ProjectM.Terrain.SurfaceFluffAllowanceSystem.WriteSurfaceFluffAllowance()
		        local2 += 1
		    endwhile
            

		    Unity.Entities.World world2 = base.World

		    ProjectM.Terrain.BeginFluffConversionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Terrain.BeginFluffConversionSystem>()
		    System.Collections.Generic.List`1<ProjectM.Terrain.FluffConversionContext> fluffConversionContexts = existingSystem2.FluffConversionContexts

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_1832DF0ED
            endif
		      = local1.
		      = local1.
		    ulong local92 = 0

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<ProjectM.Terrain.DetectNeverUsedFluffConversionSystem/FilterFluffJob>()

		    .Complete()

		    INSN_1832DF0ED:
		    local2 += 1

		    .Dispose()

		    if (local71 != 0)
                goto INSN_1832DF32E
            endif

		    if (local2 == 0)
                goto INSN_1832DF152
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 657)
                goto INSN_1832DF152
            endif

		    INSN_1832DF152:
		    throw new System.MissingMethodException()

		    if (local71 != 0)
                goto INSN_1832DF348
            endif

		    if (local2 == 0)
                goto INSN_1832DF199
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 657)
                goto INSN_1832DF199
            endif

		    INSN_1832DF199:
		    throw new System.MissingMethodException()

		    if (local71 != 0)
                goto INSN_1832DF353
            endif

		    if (local2 == 0)
                goto INSN_1832DF1E0
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 657)
                goto INSN_1832DF1E0
            endif

		    INSN_1832DF1E0:
		    throw new System.MissingMethodException()

		    if (local71 != 0)
                goto INSN_1832DF35E
            endif

		    if (local2 == 0)
                goto INSN_1832DF227
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 657)
                goto INSN_1832DF227
            endif

		    INSN_1832DF227:

		    .Dispose()

		    if (local71 != 0)
                goto INSN_1832DF369
            endif

		    if (local2 == 0)
                goto INSN_1832DF269
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 657)
                goto INSN_1832DF269
            endif

		    INSN_1832DF269:
		    throw new System.MissingMethodException()

		    if (local71 != 0)
                goto INSN_1832DF379
            endif

		    if (local2 == 0)
                goto INSN_1832DF2B0
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 657)
                goto INSN_1832DF2B0
            endif

		    INSN_1832DF2B0:

		    .System.IDisposable.Dispose()

		    if (local71 != 0)
                goto INSN_1832DF384
            endif
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_1832DF32E:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1832DF348:

		INSN_1832DF353:

		INSN_1832DF35E:

		INSN_1832DF369:
		throw new System.NullReferenceException()

		INSN_1832DF379:

		INSN_1832DF384:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.DetectNeverUsedFluffConversionSystem
	System.Void DebugWriteFluffAllowanceToTexture(Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance> fluffAllowance)
		System.Int64 local2 = 0x19000
		UnityEngine.Color32[] local3 = new UnityEngine.Color32[102400]
		System.Int32 m_Length = fluffAllowance.m_Length
		ulong local5 = 0

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = local3.HasFlag()
		    System.Int64 local8 = 255

		    System.Boolean boolean2 = local8.HasFlag()

		    System.Boolean boolean3 = local12.HasFlag(local13) //(Enum flag)

		    if (boolean3 != False)
		    endif
            

		    System.Boolean boolean4 = local16.HasFlag(local17) //(Enum flag)

		    if (boolean4 == False)
                goto INSN_1832DE690
            endif

		    INSN_1832DE690:
		     += 1
		    local5 += 1
		    local3[0] = boolean4
		endif
        
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor()

		texture2D.SetPixels32(local3) //(Color32[] colors)

		texture2D.Apply()

		System.String fullPath = System.IO.Path.GetFullPath("Assets\..\FluffDebugTexture.png") //(String path)

		System.Byte[] byteArray = UnityEngine.ImageConversion.EncodeToPNG(texture2D) //(Texture2D tex)

		System.IO.File.WriteAllBytes(fullPath, byteArray) //(String path, Byte[] bytes)

		UnityEngine.Object.DestroyImmediate(texture2D) //(Object obj)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.DetectNeverUsedFluffConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.DetectNeverUsedFluffConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


