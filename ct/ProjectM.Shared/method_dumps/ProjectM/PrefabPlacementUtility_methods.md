Type: PrefabPlacementUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabPlacementUtility
	static System.Boolean TryGetSettingsFor(UnityEngine.GameObject gameObject, ProjectM.TilePivotSettings& pivotSettings, ProjectM.TileSnapType& snapType, System.Nullable`1<ProjectM.HeightPlacementConfig>& heightPlacementConfig)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(gameObject, local5) //(Object x, Object y)

		if (boolean != False)

		    ProjectM.ITileSnappable[] components = gameObject.GetComponents<ProjectM.ITileSnappable>()
		    ulong local8 = 0
		    System.Int32 length = components.Length

		    if (local8 < length)
		        ProjectM.ITileSnappable iTileSnappable = components[local8]

		        if (local8 == 0)
		            local8 += 1
		        endif
                
		    else

		        [instruction error - managed method being called is null]
		          = boolean.
		        ulong local13 = 0
		        pivotSettings.CustomPivotPoint.y = 0
		        heightPlacementConfig.value = local13
		        heightPlacementConfig. = local13
		        heightPlacementConfig. = local13
		        heightPlacementConfig. = local13
		        heightPlacementConfig. = local13
		    endif
            
		    return local13
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabPlacementUtility
	static ProjectM.Physics.CollisionFilterFlags GetHeightCollisionFlags(UnityEngine.GameObject gameObject)
		ulong local1 = 0
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(gameObject, local3) //(Object x, Object y)

		if (boolean != False)

		    ProjectM.ITileSnappable[] components = gameObject.GetComponents<ProjectM.ITileSnappable>()
		    ulong local6 = 0
		    System.Int32 length = components.Length

		    if (local6 < length)
		        ProjectM.ITileSnappable iTileSnappable = components[local6]

		        if (local6 < local9)
		            local6 += local6
		            local6 += 1
		        endif
                
		          = local6.

		        if (local6 != 0)
                    goto INSN_182BCACB9
                endif
		        local6 += 1
		        local6 += local6
		        local6 += 312
		        local6 += constant17

		        INSN_182BCACB9:

		        if ( == local6)
                    goto INSN_182BCACE2
                endif

		        T value = .Value
		    else
		        System.Int64 local13 = 129
		    endif
            
		    return local13
		    throw new System.IndexOutOfRangeException()


