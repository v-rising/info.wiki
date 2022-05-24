Type: PlacementTypeData


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	System.Void .ctor(ProjectM.Tiles.PlacementTypeBasicFlags basicFlags, ProjectM.Tiles.PlacementTypeObjectFlags objectFlags, ProjectM.Tiles.PlacementTypeTerrainFlags terrainFlags, ProjectM.Tiles.PlacementTypeFloorFlags floorFlags, ProjectM.Tiles.PlacementTypeUnitFlags unitFlags, ProjectM.Tiles.PlacementTypeWallFlags wallFlags, ProjectM.Tiles.PlacementTypeEntranceFlags entranceFlags, ProjectM.Tiles.PlacementTypeLiquidFlags liquidFlags, System.Boolean mustMatchAll)
		this.FloorFlags = 0
		this.UnitFlags = 0
		this.WallFlags = 0
		this.EntranceFlags = 0
		this.LiquidFlags = 0
		this.MustMatchAll = 0
		this.BasicFlags = basicFlags
		this.ObjectFlags = objectFlags
		this.TerrainFlags = terrainFlags
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	System.Boolean IsEmpty()

		if (constant1 == 0)

		    if (this.ObjectFlags == constant3)

		        if (this.TerrainFlags == constant4)

		            if (this.FloorFlags == constant5)

		                if (this.UnitFlags == constant6)

		                    if (this.WallFlags == constant7)

		                        if (this.EntranceFlags == constant8)
		                            System.Boolean local1 = this.LiquidFlags == constant9
		                            return local1
		                        endif
                                
		                        ulong local2 = 0
		                        return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	System.Boolean CheckAnyOrAll(ProjectM.Tiles.PlacementTypeData types)

		if (this.MustMatchAll == False)

		    if (this.ObjectFlags <= constant2)

		        if (this.TerrainFlags <= constant2)
		            ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = types.FloorFlags

		            if (this.UnitFlags <= floorFlags)

		                if (this.WallFlags <= floorFlags)

		                    if (this.EntranceFlags <= floorFlags)
		                        return floorFlags
		                    endif
                            
		                    return True
		                endif
                        
		                ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = types.FloorFlags

		                System.Boolean boolean = this.CheckAll()
		                return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	System.Boolean CheckAny(ProjectM.Tiles.PlacementTypeData types)

		if (this.ObjectFlags <= constant1)

		    if (this.TerrainFlags <= constant1)
		        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = types.FloorFlags

		        if (this.UnitFlags <= floorFlags)

		            if (this.WallFlags <= floorFlags)

		                if (this.EntranceFlags <= floorFlags)
		                    return floorFlags
		                endif
                        
		                return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	System.Boolean CheckAll(ProjectM.Tiles.PlacementTypeData types)

		if (constant1 != 0)

		    if (constant1 != null)
                goto INSN_181D3C392
            endif
		endif
        
		ProjectM.Tiles.PlacementTypeObjectFlags objectFlags = this.ObjectFlags

		if (objectFlags == constant4)
            goto INSN_181D3C2F6
        endif

		if (objectFlags != null)
            goto INSN_181D3C392
        endif

		INSN_181D3C2F6:
		ProjectM.Tiles.PlacementTypeTerrainFlags terrainFlags = this.TerrainFlags

		if (terrainFlags == constant6)
            goto INSN_181D3C316
        endif

		if ( != terrainFlags)
            goto INSN_181D3C392
        endif

		INSN_181D3C316:
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = this.FloorFlags

		if (floorFlags == constant8)
            goto INSN_181D3C32E
        endif
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = types.FloorFlags

		if (floorFlags != null)
            goto INSN_181D3C392
        endif

		INSN_181D3C32E:
		ProjectM.Tiles.PlacementTypeUnitFlags unitFlags = this.UnitFlags

		if (unitFlags == constant9)
            goto INSN_181D3C350
        endif

		if (unitFlags != null)
            goto INSN_181D3C392
        endif

		INSN_181D3C350:
		ProjectM.Tiles.PlacementTypeWallFlags wallFlags = this.WallFlags

		if (wallFlags == constant10)
            goto INSN_181D3C371
        endif

		if (floorFlags2 != wallFlags)
            goto INSN_181D3C392
        endif

		INSN_181D3C371:
		ProjectM.Tiles.PlacementTypeEntranceFlags entranceFlags = this.EntranceFlags

		if (entranceFlags == constant11)
            goto INSN_181D3C399
        endif

		if (floorFlags2 == entranceFlags)
            goto INSN_181D3C399
        endif

		INSN_181D3C392:
		ulong local12 = 0
		return local12

		INSN_181D3C399:
		ProjectM.Tiles.PlacementTypeLiquidFlags liquidFlags = this.LiquidFlags

		if (liquidFlags != constant12)
            goto INSN_181D3C3A9
        endif
		return True

		INSN_181D3C3A9:
		System.Boolean local15 = True == liquidFlags
		return local15



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	System.Void Merge(ProjectM.Tiles.PlacementTypeData types)
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = types.FloorFlags
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	ProjectM.Tiles.PlacementTypeData GetOverlapping(ProjectM.Tiles.PlacementTypeData types)
		ulong local2 = 0
		ProjectM.Tiles.PlacementTypeObjectFlags objectFlags = types.ObjectFlags
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = types.FloorFlags
		ProjectM.Tiles.PlacementTypeUnitFlags unitFlags = types.UnitFlags
		this.BasicFlags = local4
		this.FloorFlags = floorFlags
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	System.String ToString()

		if (constant15 > 0)

		    System.String string = System.String.Format()

		    System.String string2 = System.String.Concat("[", string) //(String str0, String str1)
		endif
        
		ProjectM.Tiles.PlacementTypeObjectFlags objectFlags = this.ObjectFlags

		if (objectFlags == constant21)
            goto INSN_181D3D1F9
        endif

		System.String string3 = System.String.Format("{0}|", objectFlags) //(String format, Object arg0)

		System.String string4 = System.String.Concat("[", string3) //(String str0, String str1)

		INSN_181D3D1F9:
		ProjectM.Tiles.PlacementTypeTerrainFlags terrainFlags = this.TerrainFlags

		if (terrainFlags == constant25)
            goto INSN_181D3D239
        endif

		System.String string5 = System.String.Format("{0}|", terrainFlags) //(String format, Object arg0)

		System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)

		INSN_181D3D239:
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = this.FloorFlags

		if (floorFlags <= constant29)
            goto INSN_181D3D27B
        endif

		System.String string7 = System.String.Format("{0}|", floorFlags) //(String format, Object arg0)

		System.String string8 = System.String.Concat(string6, string7) //(String str0, String str1)

		INSN_181D3D27B:
		ProjectM.Tiles.PlacementTypeUnitFlags unitFlags = this.UnitFlags

		if (unitFlags == constant33)
            goto INSN_181D3D2BB
        endif

		System.String string9 = System.String.Format("{0}|", unitFlags) //(String format, Object arg0)

		System.String string10 = System.String.Concat(string8, string9) //(String str0, String str1)

		INSN_181D3D2BB:
		ProjectM.Tiles.PlacementTypeWallFlags wallFlags = this.WallFlags

		if (wallFlags == constant37)
            goto INSN_181D3D2FB
        endif

		System.String string11 = System.String.Format("{0}|", wallFlags) //(String format, Object arg0)

		System.String string12 = System.String.Concat(string10, string11) //(String str0, String str1)

		INSN_181D3D2FB:
		ProjectM.Tiles.PlacementTypeEntranceFlags entranceFlags = this.EntranceFlags

		if (entranceFlags == constant41)
            goto INSN_181D3D33B
        endif

		System.String string13 = System.String.Format("{0}|", entranceFlags) //(String format, Object arg0)

		System.String string14 = System.String.Concat(string12, string13) //(String str0, String str1)

		INSN_181D3D33B:
		ProjectM.Tiles.PlacementTypeLiquidFlags liquidFlags = this.LiquidFlags

		if (liquidFlags == constant45)
            goto INSN_181D3D37B
        endif

		System.String string15 = System.String.Format("{0}|", liquidFlags) //(String format, Object arg0)

		System.String string16 = System.String.Concat(string14, string15) //(String str0, String str1)

		INSN_181D3D37B:

		if (this.MustMatchAll == False)
            goto INSN_181D3D396
        endif

		System.String string17 = System.String.Concat(string16, "MustMatchAll") //(String str0, String str1)

		INSN_181D3D396:

		System.String string18 = System.String.Concat(string17, "]") //(String str0, String str1)
		return string18



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	System.Void ContentTestAttachmentFlagTags(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		  = context.

		this.CheckAttachmentFlags<ProjectM.Tiles.PlacementTypeBasicFlags>()
		  = context.

		this.CheckAttachmentFlags<ProjectM.Tiles.PlacementTypeObjectFlags>()
		  = context.

		this.CheckAttachmentFlags<ProjectM.Tiles.PlacementTypeTerrainFlags>()
		  = context.

		this.CheckAttachmentFlags<ProjectM.Tiles.PlacementTypeFloorFlags>()
		  = context.

		this.CheckAttachmentFlags<ProjectM.Tiles.PlacementTypeUnitFlags>()
		  = context.

		this.CheckAttachmentFlags<ProjectM.Tiles.PlacementTypeWallFlags>()
		  = context.

		this.CheckAttachmentFlags<ProjectM.Tiles.PlacementTypeEntranceFlags>()
		  = context.

		this.CheckAttachmentFlags<ProjectM.Tiles.PlacementTypeLiquidFlags>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	static ProjectM.Tiles.PlacementTypeData GetAllTaggedAttachmentFlags()

		System.Int64 attachmentFlags = ProjectM.Tiles.PlacementTypeData.GetAttachmentFlags<ProjectM.Tiles.PlacementTypeBasicFlags>()

		System.Int64 attachmentFlags2 = ProjectM.Tiles.PlacementTypeData.GetAttachmentFlags<ProjectM.Tiles.PlacementTypeObjectFlags>()

		System.Int64 attachmentFlags3 = ProjectM.Tiles.PlacementTypeData.GetAttachmentFlags<ProjectM.Tiles.PlacementTypeTerrainFlags>()

		System.Int64 attachmentFlags4 = ProjectM.Tiles.PlacementTypeData.GetAttachmentFlags<ProjectM.Tiles.PlacementTypeFloorFlags>()

		System.Int64 attachmentFlags5 = ProjectM.Tiles.PlacementTypeData.GetAttachmentFlags<ProjectM.Tiles.PlacementTypeUnitFlags>()

		System.Int64 attachmentFlags6 = ProjectM.Tiles.PlacementTypeData.GetAttachmentFlags<ProjectM.Tiles.PlacementTypeWallFlags>()

		System.Int64 attachmentFlags7 = ProjectM.Tiles.PlacementTypeData.GetAttachmentFlags<ProjectM.Tiles.PlacementTypeEntranceFlags>()

		System.Int64 attachmentFlags8 = ProjectM.Tiles.PlacementTypeData.GetAttachmentFlags<ProjectM.Tiles.PlacementTypeLiquidFlags>()

		..ctor()
		. = 
		. = 

		T value = .Value
		  = .
		il2cppMethodInfo. = constant34
		il2cppMethodInfo. = 
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	System.Void CheckAttachmentFlags(T enumValue, System.Boolean mustMatchAll, ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)

		if ( == 1)
		endif
        

		System.Int64 int64 = System.Convert.ToInt64(" is used as attachment flag, but does not have [AttachmentFlag] attribute on the enum value.
        
        When you add this attribute to a placement flag, all prefabs that use that flag as it's 'type' will get attachment data added to them during conversion. This causes memory overhead for all those prefabs. We want to avoid this for plants, trees, stones etc that are placed on a large scale in the regular world.
        
        Please adjust or ask Zec/Smurf for help.") //(Object value)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)
		  = typeFromHandle.

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle()

		System.String[] names = System.Enum.GetNames(typeFromHandle2) //(Type enumType)
		ulong local15 = 0
		ulong local16 = 0

		System.Int32 int32 = values.System.Collections.ICollection.get_Count()

		if (local16 >= int32)
            goto INSN_181F2A1EE
        endif

		System.Object value = values.GetValue(local15) //(Int32 index)

		if (value != 0)
            goto INSN_181F29FE2
        endif

		INSN_181F29FE2:

		if (value == 0)
            goto INSN_181F2A26D
        endif

		ProjectM.Tiles.AttachmentFlagAttribute attributeOfType = ProjectM.EnumHelper.GetAttributeOfType<ProjectM.Tiles.AttachmentFlagAttribute>()

		if (attributeOfType != 0)
            goto INSN_181F2A1E5
        endif

		System.Int64 int642 = System.Convert.ToInt64(value) //(Object value)

		if (int642 == constant41)
            goto INSN_181F2A1E5
        endif

		if (int642 != null)
            goto INSN_181F2A1E5
        endif
		System.String[] local25 = new System.String[5]
		local25[0] = "Placement Flag "
		  = value.

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle()

		System.String name = typeFromHandle3.Name
		local25[1] = name
		local25[2] = "."
		System.String string = names[local15]
		local25[3] = string
		local25[4] = " is used as attachment flag, but does not have [AttachmentFlag] attribute on the enum value.
        
        When you add this attribute to a placement flag, all prefabs that use that flag as it's 'type' will get attachment data added to them during conversion. This causes memory overhead for all those prefabs. We want to avoid this for plants, trees, stones etc that are placed on a large scale in the regular world.
        
        Please adjust or ask Zec/Smurf for help."

		System.String string2 = System.String.Concat(local25) //(String[] values)
		System.Int32 1 = 1

		ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError()

		.Add(contentIssue) //(T item)

		INSN_181F2A1E5:
		local15 += 1

		INSN_181F2A1EE:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	static System.Int64 GetAttachmentFlags()
		ulong local0 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)
		ulong local5 = 0
		ulong local6 = 0

		System.Int32 int32 = values.System.Collections.ICollection.get_Count()

		if (local6 < int32)

		    System.Object value = values.GetValue(local5) //(Int32 index)

		    if (value == 0)
		    else

		        if (value == 0)
                    goto INSN_181F2ACA1
                endif
		    endif
            

		    System.Int64 int64 = System.Convert.ToInt64(value) //(Object value)

		    ProjectM.Tiles.AttachmentFlagAttribute attributeOfType = ProjectM.EnumHelper.GetAttributeOfType<ProjectM.Tiles.AttachmentFlagAttribute>()

		    if (attributeOfType == 0)
                goto INSN_181F2AC77
            endif

		    INSN_181F2AC77:
		    local5 += 1
		endif
        
		return local0
		throw new System.NullReferenceException()

		INSN_181F2ACA1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.PlacementTypeData
	System.Void DebugLog()
		ProjectM.Tiles.PlacementTypeEntranceFlags entranceFlags = this.EntranceFlags
		ProjectM.Tiles.PlacementTypeObjectFlags objectFlags = this.ObjectFlags
		ProjectM.Tiles.PlacementTypeTerrainFlags terrainFlags = this.TerrainFlags
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = this.FloorFlags
		ProjectM.Tiles.PlacementTypeUnitFlags unitFlags = this.UnitFlags
		ProjectM.Tiles.PlacementTypeWallFlags wallFlags = this.WallFlags
		ProjectM.Tiles.PlacementTypeLiquidFlags liquidFlags = this.LiquidFlags
		System.Object[] local8 = new System.Object[9]

		if (local8 != 0)

		    if (local8 == 0)
                goto INSN_181D3CBE4
            endif
		endif
        
		local8[0] = local8

		if (local8 == 0)
            goto INSN_181D3C938
        endif

		if (local8 == 0)
            goto INSN_181D3CC04
        endif

		INSN_181D3C938:
		local8[1] = local8

		if (local8 == 0)
            goto INSN_181D3C987
        endif

		if (local8 == 0)
            goto INSN_181D3CC24
        endif

		INSN_181D3C987:
		local8[2] = local8

		if (local8 == 0)
            goto INSN_181D3C9D6
        endif

		if (local8 == 0)
            goto INSN_181D3CC44
        endif

		INSN_181D3C9D6:
		local8[3] = local8

		if (local8 == 0)
            goto INSN_181D3CA25
        endif

		if (local8 == 0)
            goto INSN_181D3CC64
        endif

		INSN_181D3CA25:
		local8[4] = local8

		if (local8 == 0)
            goto INSN_181D3CA74
        endif

		if (local8 == 0)
            goto INSN_181D3CC84
        endif

		INSN_181D3CA74:
		local8[5] = local8

		if (entranceFlags == constant56)
            goto INSN_181D3CAC6
        endif

		if (entranceFlags == constant58)
            goto INSN_181D3CCA4
        endif

		INSN_181D3CAC6:
		local8[6] = entranceFlags

		if (liquidFlags == constant63)
            goto INSN_181D3CB18
        endif

		if (liquidFlags == constant65)
            goto INSN_181D3CCC4
        endif

		INSN_181D3CB18:
		local8[7] = liquidFlags
		System.Boolean mustMatchAll = this.MustMatchAll

		if (mustMatchAll == False)
            goto INSN_181D3CB70
        endif

		if (mustMatchAll == False)
            goto INSN_181D3CCE4
        endif

		INSN_181D3CB70:
		local8[8] = mustMatchAll

		System.String string = System.String.Format("basicFlags: {0}, objectFlags: {1}, terrainFlags: {2}, floorFlags: {3}, unitFlags: {4}, wallFlags: {5}, entranceFlags: {6}, liquidFlags: {7}, MustMatchAll: {8}", local8) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_181D3CBE4:

		INSN_181D3CC04:

		INSN_181D3CC24:

		INSN_181D3CC44:

		INSN_181D3CC64:

		INSN_181D3CC84:

		INSN_181D3CCA4:

		INSN_181D3CCC4:

		INSN_181D3CCE4:


