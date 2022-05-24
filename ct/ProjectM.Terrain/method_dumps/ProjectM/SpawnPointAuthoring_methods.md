Type: SpawnPointAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPointAuthoring
	ProjectM.SpawnTableAsset GetSpawnTableAsset()

		UnityEngine.GameObject gameObject = base.gameObject

		ProjectM.SpawnRegionAuthoring componentInParent = ProjectM.GetComponentUtility.GetComponentInParent<ProjectM.SpawnRegionAuthoring>(gameObject) //(GameObject gameObject)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(componentInParent, local5) //(Object x, Object y)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		ProjectM.SpawnTableAsset spawnTable = componentInParent.SpawnTable
		return spawnTable
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPointAuthoring
	ProjectM.UnitSpawnAuthoring GetUnitSpawn()

		UnityEngine.GameObject gameObject = base.gameObject

		ProjectM.UnitSpawnAuthoring componentInParent = ProjectM.GetComponentUtility.GetComponentInParent<ProjectM.UnitSpawnAuthoring>(gameObject) //(GameObject gameObject)
		return componentInParent



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPointAuthoring
	UnityEngine.Color GetColor()

		UnityEngine.GameObject gameObject = il2cppMethodInfo.gameObject

		ProjectM.SpawnRegionAuthoring componentInParent = ProjectM.GetComponentUtility.GetComponentInParent<ProjectM.SpawnRegionAuthoring>(gameObject) //(GameObject gameObject)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(componentInParent, local5) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.GameObject gameObject2 = il2cppMethodInfo.gameObject

		    ProjectM.UnitSpawnAuthoring componentInParent2 = ProjectM.GetComponentUtility.GetComponentInParent<ProjectM.UnitSpawnAuthoring>(gameObject2) //(GameObject gameObject)
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(componentInParent2, local11) //(Object x, Object y)

		    if (boolean2 == False)

		        UnityEngine.Color magenta = UnityEngine.Color.magenta
		        this. = constant21
		        return this
		    endif
            
		    UnityEngine.Color color = componentInParent2.Color

		    if (componentInParent2.SpawnType != 2)
                goto INSN_182A25390
            endif
		    ProjectM.PathAuthoring patrolPath = componentInParent2.PatrolPath
		    ulong local18 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(patrolPath, local18) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_182A25390
            endif
		    ProjectM.PathAuthoring patrolPath2 = componentInParent2.PatrolPath
		    UnityEngine.Color pathColor = patrolPath2.PathColor

		    INSN_182A25390:
		    System.Single local22 = pathColor * 0.8
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPointAuthoring
	UnityEngine.Mesh GetOptionalMesh(ProjectM.SpawnTableAsset asset, System.Single& scale)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(asset, local4) //(Object x, Object y)

		if (boolean == False)
		    System.Single customGizmoMeshScale = asset.CustomGizmoMeshScale
		    scale.m_value = customGizmoMeshScale
		    UnityEngine.Mesh customGizmoMesh = asset.CustomGizmoMesh
		    return customGizmoMesh
		endif
        
		ulong local8 = 0
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPointAuthoring
	UnityEngine.Mesh GetOptionalMesh2(ProjectM.SpawnTableAsset asset, System.Single& scale)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(asset, local4) //(Object x, Object y)

		if (boolean == False)
		    System.Single customGizmoMeshScale = asset.CustomGizmoMeshScale
		    scale.m_value = customGizmoMeshScale
		    UnityEngine.Mesh customGizmoMesh2 = asset.CustomGizmoMesh2
		    return customGizmoMesh2
		endif
        
		ulong local8 = 0
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPointAuthoring
	System.Boolean TryGetTileSnappingSettings(ProjectM.TilePivotSettings& pivotSettings, ProjectM.TileSnapType& snapType, System.Nullable`1<ProjectM.HeightPlacementConfig>& heightPlacementConfig)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor("Not supported outside of editor.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPointAuthoring
	System.Void .ctor()

		base..ctor()
		return


