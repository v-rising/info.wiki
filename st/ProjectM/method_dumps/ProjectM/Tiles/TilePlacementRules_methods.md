Type: TilePlacementRules


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TilePlacementRules
	static ProjectM.Tiles.TilePlacementRules/PlacementDataResult GetPlacementDataResult(ProjectM.PlacementData previewPlacementData, ProjectM.PlacementData existingPlacementData)
		ulong local2 = 0

		System.Boolean isEmpty = .IsEmpty()

		if (isEmpty == False)
		      = existingPlacementData.
		    local2.m_value = constant4
		    ProjectM.Tiles.PlacementTypeData requirements = existingPlacementData.Requirements
		    local2. = 
		    ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = existingPlacementData.Requirements.FloorFlags
		    local2. = requirements
		    ProjectM.Tiles.PlacementTypeData restrictions = existingPlacementData.Restrictions
		    local2. = floorFlags
		    ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = existingPlacementData.Restrictions.FloorFlags
		    local2. = restrictions
		    ProjectM.Tiles.PlacementTypeData replaces = existingPlacementData.Replaces
		    local2. = floorFlags2
		    ProjectM.Tiles.PlacementTypeFloorFlags floorFlags3 = existingPlacementData.Replaces.FloorFlags
		    local2. = replaces
		    ProjectM.Tiles.PlacementTypeData attachesTo = existingPlacementData.AttachesTo
		    local2. = floorFlags3
		    ProjectM.Tiles.PlacementTypeFloorFlags floorFlags4 = existingPlacementData.AttachesTo.FloorFlags
		    local2. = attachesTo
		    local2. = floorFlags4

		    System.Boolean boolean = .CheckAnyOrAll(attachesTo) //(PlacementTypeData types)
		endif
        

		System.Boolean isEmpty2 = .IsEmpty()

		if (isEmpty2 != False)
            goto INSN_184BC89B2
        endif
		  = existingPlacementData.
		il2cppMethodInfo. = constant9
		ProjectM.Tiles.PlacementTypeData requirements2 = existingPlacementData.Requirements
		il2cppMethodInfo. = 
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags5 = existingPlacementData.Requirements.FloorFlags
		il2cppMethodInfo. = requirements2
		ProjectM.Tiles.PlacementTypeData restrictions2 = existingPlacementData.Restrictions
		il2cppMethodInfo. = floorFlags5
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags6 = existingPlacementData.Restrictions.FloorFlags
		il2cppMethodInfo. = restrictions2
		ProjectM.Tiles.PlacementTypeData replaces2 = existingPlacementData.Replaces
		il2cppMethodInfo. = floorFlags6
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags7 = existingPlacementData.Replaces.FloorFlags
		il2cppMethodInfo. = replaces2
		ProjectM.Tiles.PlacementTypeData attachesTo2 = existingPlacementData.AttachesTo
		il2cppMethodInfo. = floorFlags7
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags8 = existingPlacementData.AttachesTo.FloorFlags
		il2cppMethodInfo. = attachesTo2
		il2cppMethodInfo. = floorFlags8
		ulong local26 = 0

		System.Boolean boolean2 = .CheckAnyOrAll(attachesTo2) //(PlacementTypeData types)

		INSN_184BC89B2:

		System.Boolean isEmpty3 = .IsEmpty()

		if (isEmpty3 != False)
            goto INSN_184BC8A58
        endif
		  = existingPlacementData.
		local26.m_value = constant14
		ProjectM.Tiles.PlacementTypeData requirements3 = existingPlacementData.Requirements
		local26. = floorFlags8
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags9 = existingPlacementData.Requirements.FloorFlags
		local26. = requirements3
		ProjectM.Tiles.PlacementTypeData restrictions3 = existingPlacementData.Restrictions
		local26. = floorFlags9
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags10 = existingPlacementData.Restrictions.FloorFlags
		local26. = restrictions3
		ProjectM.Tiles.PlacementTypeData replaces3 = existingPlacementData.Replaces
		local26. = floorFlags10
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags11 = existingPlacementData.Replaces.FloorFlags
		local26. = replaces3
		ProjectM.Tiles.PlacementTypeData attachesTo3 = existingPlacementData.AttachesTo
		local26. = floorFlags11
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags12 = existingPlacementData.AttachesTo.FloorFlags
		local26. = attachesTo3
		local26. = floorFlags12

		System.Boolean boolean3 = .CheckAnyOrAll(attachesTo3) //(PlacementTypeData types)

		INSN_184BC8A58:
		ulong local41 = 0

		System.Boolean isEmpty4 = .IsEmpty()

		if (isEmpty4 != False)
            goto INSN_184BC8AF7
        endif
		  = existingPlacementData.
		local41.m_value = constant18
		ProjectM.Tiles.PlacementTypeData requirements4 = existingPlacementData.Requirements
		local41. = floorFlags12
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags13 = existingPlacementData.Requirements.FloorFlags
		local41. = requirements4
		ProjectM.Tiles.PlacementTypeData restrictions4 = existingPlacementData.Restrictions
		local41. = floorFlags13
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags14 = existingPlacementData.Restrictions.FloorFlags
		local41. = restrictions4
		ProjectM.Tiles.PlacementTypeData replaces4 = existingPlacementData.Replaces
		local41. = floorFlags14
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags15 = existingPlacementData.Replaces.FloorFlags
		local41. = replaces4
		ProjectM.Tiles.PlacementTypeData attachesTo4 = existingPlacementData.AttachesTo
		local41. = floorFlags15
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags16 = existingPlacementData.AttachesTo.FloorFlags
		local41. = attachesTo4
		local41. = floorFlags16

		System.Boolean boolean4 = .CheckAnyOrAll(attachesTo4) //(PlacementTypeData types)

		INSN_184BC8AF7:
		return boolean4



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TilePlacementRules
	System.Void .ctor()

		base..ctor()
		return


