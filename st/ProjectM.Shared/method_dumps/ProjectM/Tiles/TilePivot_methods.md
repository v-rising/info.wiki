Type: TilePivot


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TilePivot
	static Unity.Mathematics.int2 GetTileRotationOffset(ProjectM.TilePivotSettings settings, ProjectM.Tiles.TileRotation tileRotation)
		ulong local2 = 0

		if (tileRotation != constant6)
		    System.Single single = settings.CustomPivotPoint.y
		    ulong local4 = 0

		    Unity.Mathematics.bool2 pivotInCenterOfTile = ProjectM.Tiles.TilePivot.GetPivotInCenterOfTile()

		    if (tileRotation != constant8)
		    endif
            

		    if (local4 == 0)
                goto INSN_180FDA0D0
            endif

		    if (local4 == 0)
                goto INSN_180FDA0C1
            endif

		    if (local4 == 1)
                goto INSN_180FDA0AF
            endif

		    System.String string = System.String.Format("GetTileRotationOffset() - Should not reach here! {0}", pivotInCenterOfTile) //(String format, Object arg0)
		    ulong local8 = 0

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return local2

		    INSN_180FDA0AF:

		    INSN_180FDA0C1:

		    INSN_180FDA0D0:
		else
		endif
        
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TilePivot
	static Unity.Mathematics.float2 GetPivotOffset(ProjectM.TilePivotSettings settings, ProjectM.Tiles.TileRotation tileRotation)
		System.Single single = settings.CustomPivotPoint.y

		Unity.Mathematics.bool2 pivotInCenterOfTile = ProjectM.Tiles.TilePivot.GetPivotInCenterOfTile()

		if (tileRotation != constant2)
		endif
        

		if (pivotInCenterOfTile == 0)
            goto INSN_180FD9F80
        endif

		INSN_180FD9F80:

		if (pivotInCenterOfTile != 0)
            goto INSN_180FD9F8E
        endif

		INSN_180FD9F8E:
		return pivotInCenterOfTile



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TilePivot
	static Unity.Mathematics.int2 PositionToTile(ProjectM.TilePivotSettings settings, Unity.Mathematics.float2 position, ProjectM.Tiles.TileRotation tileRotation)
		System.Single local4 =  * 2
		System.Single local5 =  * 2
		System.Single single = settings.CustomPivotPoint.y

		Unity.Mathematics.bool2 pivotInCenterOfTile = ProjectM.Tiles.TilePivot.GetPivotInCenterOfTile()

		if (tileRotation != constant2)
		endif
        

		if (pivotInCenterOfTile == 0)
            goto INSN_180FDA17C
        endif

		System.Int32 int32 = UnityEngine.Mathf.FloorToInt(local5) //(Single f)

		INSN_180FDA17C:

		System.Int32 int322 = UnityEngine.Mathf.RoundToInt(local5) //(Single f)
		local5 = local4

		if (pivotInCenterOfTile == 0)
            goto INSN_180FDA199
        endif

		System.Int32 int323 = UnityEngine.Mathf.FloorToInt(local5) //(Single f)

		INSN_180FDA199:

		System.Int32 int324 = UnityEngine.Mathf.RoundToInt(local5) //(Single f)
		return int322



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TilePivot
	static Unity.Mathematics.int2 ToSnappedTile(ProjectM.TilePivotSettings settings, Unity.Mathematics.float2 unsnappedTile, ProjectM.Tiles.TileRotation tileRotation)
		System.Single single = settings.CustomPivotPoint.y

		Unity.Mathematics.bool2 pivotInCenterOfTile = ProjectM.Tiles.TilePivot.GetPivotInCenterOfTile()

		if (tileRotation != constant2)
		endif
        

		if (pivotInCenterOfTile == 0)
            goto INSN_180FDA23D
        endif

		System.Int32 int32 = UnityEngine.Mathf.FloorToInt()

		INSN_180FDA23D:

		System.Int32 int322 = UnityEngine.Mathf.RoundToInt()

		if (pivotInCenterOfTile == 0)
            goto INSN_180FDA26F
        endif

		System.Int32 int323 = UnityEngine.Mathf.FloorToInt()
		return int322

		INSN_180FDA26F:

		System.Int32 int324 = UnityEngine.Mathf.RoundToInt()
		return int322



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TilePivot
	static Unity.Mathematics.bool2 GetPivotInCenterOfTile(ProjectM.TilePivotSettings settings)
		ulong local1 = 0

		if (constant6 != 0)

		    if (constant6 != 0)

		        if (constant6 != 0)

		            if (constant6 != 1)

		                System.String string = System.String.Format()

		                UnityEngine.Debug.LogError(string) //(Object message)
		                return local1
		            endif
                    
		            return local1
		        endif
                
		        return local8
		    endif
            
		endif
        
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TilePivot
	static Unity.Mathematics.bool2 RotatePivotInCenter(Unity.Mathematics.bool2 pivotInCenter, ProjectM.Tiles.TileRotation tileRotation)

		if (tileRotation != constant1)
		endif
        
		return pivotInCenter


