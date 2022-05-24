Type: TileBlobUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobUtilities
	static System.Void DrawWireframe(Unity.Mathematics.float3 worldOffset, ProjectM.Roofs.TileBlobRootType rootType, ProjectM.Terrain.OrthogonalRotation rotation, System.Boolean drawAsGizmo)
		ulong local4 = 0
		System.Int32 local5 = rotation.value__
		System.Byte local6 = rootType.value__

		if (rootType <= constant2)
		    System.Byte local7 = rootType.value__
		    worldOffset += constant3
		    System.Int64 local77 = 128
		    System.Int64 local78 = 32
		    System.Int64 local79 = 64
		    System.Int64 local80 = 8
		    System.Int64 local81 = 16
		    System.Int64 local82 = 2
		    System.Int64 local83 = 4
		    System.Int64 local84 = 1
		    System.Boolean local85 = local82 != 0
		    System.Boolean local86 = local83 != 0
		    System.Boolean local87 = local80 != 0
		    System.Boolean local88 = local81 != 0
		    System.Boolean local89 = local78 != 0
		    System.Boolean local90 = local79 != 0
		    System.Boolean local91 = local77 != 0

		    ProjectM.Roofs.TileBlobDefinition tileBlobDefinition = .Rotate()
		    System.Boolean local101 = tileBlobDefinition != 0
		    System.Single single = worldOffset.z
		    System.Single single2 = worldOffset.z
		    System.Boolean local104 = tileBlobDefinition != 0
		    System.Boolean local105 = tileBlobDefinition != 0
		    System.Single single3 = worldOffset.z
		    System.Boolean local107 = tileBlobDefinition != 0
		    System.Single single4 = worldOffset.z

		    if (tileBlobDefinition == null)

		        if (tileBlobDefinition != null)
		        endif
                

		        if (tileBlobDefinition != 0)
		        else
		        else
		            System.Boolean local111 = tileBlobDefinition != 0
		        endif
                
		        System.Single single5 = worldOffset.z

		        if (tileBlobDefinition != null)
                    goto INSN_182CA7C2F
                endif

		        if (tileBlobDefinition == null)
                    goto INSN_182CA7C3D
                endif

		        INSN_182CA7C2F:

		        if (tileBlobDefinition == 0)
                    goto INSN_182CA7C38
                endif

		        INSN_182CA7C38:

		        INSN_182CA7C3D:
		        System.Boolean local114 = tileBlobDefinition != 0
		        System.Single single6 = worldOffset.z

		        if (tileBlobDefinition != null)
                    goto INSN_182CA7CBC
                endif

		        if (tileBlobDefinition == null)
                    goto INSN_182CA7CCA
                endif

		        INSN_182CA7CBC:

		        if (tileBlobDefinition == 0)
                    goto INSN_182CA7CC5
                endif

		        INSN_182CA7CC5:
		        ulong local116 = 0

		        INSN_182CA7CCA:
		        System.Boolean local117 = tileBlobDefinition != 0
		        System.Single single7 = worldOffset.z

		        if (tileBlobDefinition != null)
                    goto INSN_182CA7D58
                endif

		        if (tileBlobDefinition != null)
                    goto INSN_182CA7D58
                endif
		        System.Boolean local119 = tileBlobDefinition != 0

		        INSN_182CA7D58:

		        if (tileBlobDefinition == 0)
                    goto INSN_182CA7D61
                endif

		        INSN_182CA7D61:
		        ulong local120 = 0
		        System.Single single8 = worldOffset.z

		        if (rootType == constant28)
                    goto INSN_182CA7E07
                endif

		        INSN_182CA7E07:

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()

		        ProjectM.Roofs.TileBlobUtilities.DrawLine()
		        return
		    endif
            

		    System.String string = worldOffset.ToString()

		    System.String string2 = System.String.Concat("GetStandardBlobType ", string) //(String str0, String str1)
		    System.NotImplementedException notImplementedException = new System.NotImplementedException()

		    notImplementedException..ctor(string2) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobUtilities
	static System.Void DrawLine(Unity.Mathematics.float3 pos1, Unity.Mathematics.float3 pos2, System.Boolean drawAsGizmo)
		System.Single single = pos1.z

		if (drawAsGizmo == False)

		    [instruction error - managed method being called is null]
		      = single.
		    System.Single single2 = pos2.z

		    [instruction error - managed method being called is null]
		      = single2.

		    UnityEngine.Color white = UnityEngine.Color.white

		    UnityEngine.Debug.DrawLine()
		else

		    [instruction error - managed method being called is null]
		      = single.
		    System.Single single3 = pos2.z

		    [instruction error - managed method being called is null]
		      = single3.

		    UnityEngine.Gizmos.DrawLine()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobUtilities
	static Unity.Mathematics.float3 GetCornerCoord(Unity.Mathematics.float3 worldOffset, Unity.Mathematics.int2 tileCoord, System.Boolean isSet)
		  = tileCoord.
		System.Single local3 =  * 0.5
		System.Single local4 =  * 0.5
		worldOffset.z = il2cppMethodInfo
		return worldOffset



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobUtilities
	static Unity.Mathematics.float3 GetEdgeCoord(Unity.Mathematics.float3 worldOffset, Unity.Mathematics.int2 tileCoord, System.Boolean cornerA, System.Boolean edge, System.Boolean cornerB, System.Boolean& fullEdge)

		if (edge != constant1)
		else
		endif
        

		if (constant1 != 0)
            goto INSN_182CA835B
        endif

		if (constant1 == 0)
            goto INSN_182CA8356
        endif

		INSN_182CA8356:

		INSN_182CA835B:
		  = tileCoord.
		System.Single local9 =  * 0.5
		System.Single local10 =  * 0.5
		worldOffset.z = local10
		return worldOffset



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobUtilities
	static System.Void DrawBox(Unity.Mathematics.int2 cornerCoord, Unity.Mathematics.float3 worldCoord)
		System.Single single = worldCoord.z
		ulong local4 = 0

		[instruction error - managed method being called is null]
		  = local4.

		[instruction error - managed method being called is null]
		  = local6.

		UnityEngine.Gizmos.DrawCube()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobUtilities
	static Unity.Mathematics.float3 GetCoord(System.Int32 tileX, System.Int32 tileZ, System.Single yHeightFactor)
		ulong local3 = 0
		ulong local4 = 0
		System.Single local5 = local4 * 0.5
		System.Single local6 = local3 * 0.5
		tileX. = 
		tileX. = local5
		tileX.m_value = local6
		return tileX



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobUtilities
	static Unity.Mathematics.float2 GetCoord(System.Int32 tileX, System.Int32 tileZ)
		ulong local2 = 0
		ulong local3 = 0
		System.Single local4 = local2 * 0.5
		System.Single local5 = local3 * 0.5
		System.Single local6 = local4 * 5
		System.Single local7 = local5 * 5
		return 


