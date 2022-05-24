Type: PlacedChunkData


	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData
	System.String GetName()

		System.String string = this.ToString()

		System.String string2 = System.String.Concat("TerrainChunk:", string) //(String str0, String str1)
		return string2



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData
	System.Void CanLoadSaveFrom(ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData previousVersion, ProjectM.Compatibility.PersistenceCompatibilityChecker checker)
		  = previousVersion.

		[instruction error - managed method being called is null]

		if ("Placed Chunks have mismatching StaticTransforms. This will cause saved objects to appear in the wrong location." != 0)
		      = previousVersion.

		    System.String string = System.String.Format()
		    System.Int32 2 = 2

		    checker.CompatibilityIssue(2, string) //(PersistenceIssueType persistenceIssueType, String issue)
		endif
        
		ProjectM.Terrain.OrthogonalRotation chunkRotation = this.ChunkRotation
		  = previousVersion.

		if (chunkRotation == "Placed Chunks have mismatching StaticTransforms. This will cause saved objects to appear in the wrong location.")
            goto INSN_1848B4F08
        endif
		  = previousVersion.

		System.String string2 = System.String.Format("Placed Chunks have mismatching ChunkRotations. Now: '{0}', Previous: '{1}'", "Placed Chunks have mismatching StaticTransforms. This will cause saved objects to appear in the wrong location.", "Placed Chunks have mismatching StaticTransforms. This will cause saved objects to appear in the wrong location.") //(String format, Object arg0, Object arg1)
		System.Int32 2 = 2

		checker.CompatibilityIssue(2, string2) //(PersistenceIssueType persistenceIssueType, String issue)

		INSN_1848B4F08:
		  = previousVersion.

		System.Boolean boolean = ProjectM.Terrain.SubSceneGUID.op_Inequality()

		if (boolean == False)
            goto INSN_1848B4FEE
        endif
		  = previousVersion.

		System.String string3 = System.String.Format("Placed Chunks have mismatching SceneGUIDs. Now: '{0}', Previous: '{1}'", boolean, boolean) //(String format, Object arg0, Object arg1)
		System.Int32 2 = 2

		checker.CompatibilityIssue(2, string3) //(PersistenceIssueType persistenceIssueType, String issue)

		INSN_1848B4FEE:
		Unity.Mathematics.float4x4[] staticTransforms = this.StaticTransforms
		ulong local25 = 0

		if (staticTransforms == 0)
            goto INSN_1848B4FFF
        endif
		System.Int32 length = staticTransforms.Length

		INSN_1848B4FFF:
		Unity.Mathematics.float4x4[] staticTransforms2 = previousVersion.StaticTransforms

		if (staticTransforms2 == 0)
            goto INSN_1848B500D
        endif
		System.Int32 length2 = staticTransforms2.Length

		INSN_1848B500D:

		if (local25 != length2)
            goto INSN_1848B5028
        endif

		if (local25 <= 0)
            goto INSN_1848B5043
        endif

		System.Boolean boolean2 = System.Linq.Enumerable.SequenceEqual<Unity.Mathematics.float4x4>(staticTransforms, staticTransforms2) //(IEnumerable`1 first, IEnumerable`1 second)

		if (boolean2 != False)
            goto INSN_1848B5043
        endif

		INSN_1848B5028:
		System.Int32 2 = 2

		checker.CompatibilityIssue(2, "Placed Chunks have mismatching StaticTransforms. This will cause saved objects to appear in the wrong location.") //(PersistenceIssueType persistenceIssueType, String issue)

		INSN_1848B5043:

		checker.CheckHashSetCompatibility<ProjectM.AssetGuid>()
		return
		throw new System.NullReferenceException()


