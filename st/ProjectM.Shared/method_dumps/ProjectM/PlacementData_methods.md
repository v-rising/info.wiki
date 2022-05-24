Type: PlacementData


	Generated Pseudocode:

	Declaring Type: ProjectM.PlacementData
	System.Boolean CheckAll(ProjectM.PlacementData placementData)
		  = placementData.
		il2cppMethodInfo. = constant2
		ProjectM.Tiles.PlacementTypeData requirements = placementData.Requirements
		il2cppMethodInfo. = 
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = placementData.Requirements.FloorFlags
		il2cppMethodInfo. = requirements
		ProjectM.Tiles.PlacementTypeData restrictions = placementData.Restrictions
		il2cppMethodInfo. = floorFlags
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = placementData.Restrictions.FloorFlags
		il2cppMethodInfo. = restrictions
		ProjectM.Tiles.PlacementTypeData replaces = placementData.Replaces
		il2cppMethodInfo. = floorFlags2
		ProjectM.Tiles.PlacementTypeData attachesTo = placementData.AttachesTo
		il2cppMethodInfo. = replaces
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags3 = placementData.Replaces.FloorFlags
		il2cppMethodInfo. = floorFlags3
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags4 = placementData.AttachesTo.FloorFlags
		il2cppMethodInfo. = attachesTo
		il2cppMethodInfo. = floorFlags4

		System.Boolean boolean = this.CheckAll()

		if (boolean != False)
		      = placementData.
		    this.Types = constant4
		    ProjectM.Tiles.PlacementTypeData requirements2 = placementData.Requirements
		    this. = attachesTo
		    ProjectM.Tiles.PlacementTypeFloorFlags floorFlags5 = placementData.Requirements.FloorFlags
		    this.Requirements = requirements2
		    ProjectM.Tiles.PlacementTypeData restrictions2 = placementData.Restrictions
		    this.Requirements.FloorFlags = floorFlags5
		    ProjectM.Tiles.PlacementTypeFloorFlags floorFlags6 = placementData.Restrictions.FloorFlags
		    this.Restrictions = restrictions2
		    ProjectM.Tiles.PlacementTypeData replaces2 = placementData.Replaces
		    this.Restrictions.FloorFlags = floorFlags6
		    ProjectM.Tiles.PlacementTypeFloorFlags floorFlags7 = placementData.Replaces.FloorFlags
		    this.Replaces = replaces2
		    ProjectM.Tiles.PlacementTypeData attachesTo2 = placementData.AttachesTo
		    this.Replaces.FloorFlags = floorFlags7
		    ProjectM.Tiles.PlacementTypeFloorFlags floorFlags8 = placementData.AttachesTo.FloorFlags
		    this.AttachesTo = attachesTo2
		    this.AttachesTo.FloorFlags = floorFlags8

		    System.Boolean boolean2 = .CheckAll()

		    if (boolean2 != False)
		          = placementData.
		        this.Requirements = constant7
		        ProjectM.Tiles.PlacementTypeData requirements3 = placementData.Requirements
		        this.Requirements = floorFlags8
		        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags9 = placementData.Requirements.FloorFlags
		        this.Requirements = requirements3
		        ProjectM.Tiles.PlacementTypeData restrictions3 = placementData.Restrictions
		        this.Requirements = floorFlags9
		        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags10 = placementData.Restrictions.FloorFlags
		        this.Requirements = restrictions3
		        ProjectM.Tiles.PlacementTypeData replaces3 = placementData.Replaces
		        this.Requirements = floorFlags10
		        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags11 = placementData.Replaces.FloorFlags
		        this.Requirements = replaces3
		        ProjectM.Tiles.PlacementTypeData attachesTo3 = placementData.AttachesTo
		        this.Requirements = floorFlags11
		        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags12 = placementData.AttachesTo.FloorFlags
		        this.Requirements = attachesTo3
		        this.Requirements = floorFlags12

		        System.Boolean boolean3 = .CheckAll()

		        if (boolean3 != False)
		              = placementData.
		            this.Restrictions = constant10
		            ProjectM.Tiles.PlacementTypeData requirements4 = placementData.Requirements
		            this.Restrictions = floorFlags12
		            ProjectM.Tiles.PlacementTypeFloorFlags floorFlags13 = placementData.Requirements.FloorFlags
		            this.Restrictions = requirements4
		            ProjectM.Tiles.PlacementTypeData restrictions4 = placementData.Restrictions
		            this.Restrictions = floorFlags13
		            ProjectM.Tiles.PlacementTypeFloorFlags floorFlags14 = placementData.Restrictions.FloorFlags
		            this.Restrictions = restrictions4
		            ProjectM.Tiles.PlacementTypeData replaces4 = placementData.Replaces
		            this.Restrictions = floorFlags14
		            ProjectM.Tiles.PlacementTypeFloorFlags floorFlags15 = placementData.Replaces.FloorFlags
		            this.Restrictions = replaces4
		            ProjectM.Tiles.PlacementTypeData attachesTo4 = placementData.AttachesTo
		            this.Restrictions = floorFlags15
		            ProjectM.Tiles.PlacementTypeFloorFlags floorFlags16 = placementData.AttachesTo.FloorFlags
		            this.Restrictions = attachesTo4
		            this.Restrictions = floorFlags16

		            System.Boolean boolean4 = .CheckAll()

		            if (boolean4 != False)
		                  = placementData.
		                boolean4.m_value = constant13
		                ProjectM.Tiles.PlacementTypeData requirements5 = placementData.Requirements
		                boolean4. = floorFlags16
		                ProjectM.Tiles.PlacementTypeFloorFlags floorFlags17 = placementData.Requirements.FloorFlags
		                boolean4. = requirements5
		                ProjectM.Tiles.PlacementTypeData restrictions5 = placementData.Restrictions
		                boolean4. = floorFlags17
		                ProjectM.Tiles.PlacementTypeFloorFlags floorFlags18 = placementData.Restrictions.FloorFlags
		                boolean4. = restrictions5
		                ProjectM.Tiles.PlacementTypeData replaces5 = placementData.Replaces
		                boolean4. = floorFlags18
		                ProjectM.Tiles.PlacementTypeFloorFlags floorFlags19 = placementData.Replaces.FloorFlags
		                boolean4. = replaces5
		                ProjectM.Tiles.PlacementTypeData attachesTo5 = placementData.AttachesTo
		                boolean4. = floorFlags19
		                ProjectM.Tiles.PlacementTypeFloorFlags floorFlags20 = placementData.AttachesTo.FloorFlags
		                boolean4. = attachesTo5
		                boolean4. = floorFlags20

		                System.Boolean boolean5 = .CheckAll()
		            else
		                ulong local52 = 0
		            endif
                    
		            return local52



	Generated Pseudocode:

	Declaring Type: ProjectM.PlacementData
	System.Void Merge(ProjectM.PlacementData data)
		  = data.
		il2cppMethodInfo. = constant2
		ProjectM.Tiles.PlacementTypeData requirements = data.Requirements
		il2cppMethodInfo. = 
		il2cppMethodInfo. = requirements
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = data.Requirements.FloorFlags
		ProjectM.Tiles.PlacementTypeData restrictions = data.Restrictions
		il2cppMethodInfo. = floorFlags
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = data.Restrictions.FloorFlags
		il2cppMethodInfo. = restrictions
		ProjectM.Tiles.PlacementTypeData replaces = data.Replaces
		il2cppMethodInfo. = floorFlags2
		ProjectM.Tiles.PlacementTypeData attachesTo = data.AttachesTo
		il2cppMethodInfo. = replaces
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags3 = data.Replaces.FloorFlags
		il2cppMethodInfo. = floorFlags3
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags4 = data.AttachesTo.FloorFlags
		il2cppMethodInfo. = attachesTo
		  = data.
		il2cppMethodInfo. = floorFlags4
		this.Types = constant3
		ProjectM.Tiles.PlacementTypeData requirements2 = data.Requirements
		this. = attachesTo
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags5 = data.Requirements.FloorFlags
		this.Requirements = requirements2
		ProjectM.Tiles.PlacementTypeData restrictions2 = data.Restrictions
		this.Requirements.FloorFlags = floorFlags5
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags6 = data.Restrictions.FloorFlags
		this.Restrictions = restrictions2
		ProjectM.Tiles.PlacementTypeData replaces2 = data.Replaces
		this.Restrictions.FloorFlags = floorFlags6
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags7 = data.Replaces.FloorFlags
		this.Replaces = replaces2
		ProjectM.Tiles.PlacementTypeData attachesTo2 = data.AttachesTo
		this.Replaces.FloorFlags = floorFlags7
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags8 = data.AttachesTo.FloorFlags
		this.AttachesTo = attachesTo2
		this.AttachesTo.FloorFlags = floorFlags8
		this.Types = constant4
		  = data.
		ProjectM.Tiles.PlacementTypeData requirements3 = data.Requirements
		this. = floorFlags8
		this.Requirements = requirements3
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags9 = data.Requirements.FloorFlags
		ProjectM.Tiles.PlacementTypeData restrictions3 = data.Restrictions
		this.Requirements.FloorFlags = floorFlags9
		this.Restrictions = restrictions3
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags10 = data.Restrictions.FloorFlags
		ProjectM.Tiles.PlacementTypeData replaces3 = data.Replaces
		this.Restrictions.FloorFlags = floorFlags10
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags11 = data.Replaces.FloorFlags
		this.Replaces = replaces3
		ProjectM.Tiles.PlacementTypeData attachesTo3 = data.AttachesTo
		this.Replaces.FloorFlags = floorFlags11
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags12 = data.AttachesTo.FloorFlags
		this.AttachesTo = attachesTo3
		this.AttachesTo.FloorFlags = floorFlags12
		  = data.
		this.Types = constant5
		ProjectM.Tiles.PlacementTypeData requirements4 = data.Requirements
		this. = floorFlags12
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags13 = data.Requirements.FloorFlags
		this.Requirements = requirements4
		ProjectM.Tiles.PlacementTypeData restrictions4 = data.Restrictions
		this.Requirements.FloorFlags = floorFlags13
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags14 = data.Restrictions.FloorFlags
		this.Restrictions = restrictions4
		ProjectM.Tiles.PlacementTypeData replaces4 = data.Replaces
		this.Restrictions.FloorFlags = floorFlags14
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags15 = data.Replaces.FloorFlags
		this.Replaces = replaces4
		ProjectM.Tiles.PlacementTypeData attachesTo4 = data.AttachesTo
		this.Replaces.FloorFlags = floorFlags15
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags16 = data.AttachesTo.FloorFlags
		this.AttachesTo = attachesTo4
		this.AttachesTo.FloorFlags = floorFlags16
		  = data.
		this.Types = constant6
		this. = floorFlags16
		ProjectM.Tiles.PlacementTypeData requirements5 = data.Requirements
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags17 = data.Requirements.FloorFlags
		this.Requirements = requirements5
		ProjectM.Tiles.PlacementTypeData restrictions5 = data.Restrictions
		this.Requirements.FloorFlags = floorFlags17
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags18 = data.Restrictions.FloorFlags
		this.Restrictions = restrictions5
		ProjectM.Tiles.PlacementTypeData replaces5 = data.Replaces
		this.Restrictions.FloorFlags = floorFlags18
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags19 = data.Replaces.FloorFlags
		this.Replaces = replaces5
		ProjectM.Tiles.PlacementTypeData attachesTo5 = data.AttachesTo
		this.Replaces.FloorFlags = floorFlags19
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags20 = data.AttachesTo.FloorFlags
		this.AttachesTo = attachesTo5
		this.AttachesTo.FloorFlags = floorFlags20
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlacementData
	System.String ToString()

		if (constant10 == 0)

		    if ( == 0)

		        if ( == 0)

		            if ( == 0)

		                if ( == 0)

		                    if ( == 0)

		                        if ( == 0)

		                            if ( != 0)
		                            endif
                                    
		                              = this.

		                            System.String string = System.String.Format("Types={0} ", "") //(String format, Object arg0)

		                            System.String string2 = System.String.Concat("", string) //(String str0, String str1)
		                        endif
                                

		                        if (this.Requirements != 0)
                                    goto INSN_181D3BB33
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BB33
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BB33
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BB33
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BB33
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BB33
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BB33
                                endif

		                        if ( == 0)
                                    goto INSN_181D3BB79
                                endif

		                        INSN_181D3BB33:
		                        ProjectM.Tiles.PlacementTypeData requirements = this.Requirements
		                        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = this.Requirements.FloorFlags

		                        System.String string3 = System.String.Format("Requirements={0} ", "") //(String format, Object arg0)

		                        System.String string4 = System.String.Concat("", string3) //(String str0, String str1)

		                        INSN_181D3BB79:

		                        if (this.Restrictions != 0)
                                    goto INSN_181D3BBAB
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BBAB
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BBAB
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BBAB
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BBAB
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BBAB
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BBAB
                                endif

		                        if ( == 0)
                                    goto INSN_181D3BBF1
                                endif

		                        INSN_181D3BBAB:
		                        ProjectM.Tiles.PlacementTypeData restrictions = this.Restrictions
		                        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = this.Restrictions.FloorFlags

		                        System.String string5 = System.String.Format("Restrictions={0} ", string4) //(String format, Object arg0)

		                        System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)

		                        INSN_181D3BBF1:

		                        if (this.Replaces != 0)
                                    goto INSN_181D3BC23
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BC23
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BC23
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BC23
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BC23
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BC23
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BC23
                                endif

		                        if ( == 0)
                                    goto INSN_181D3BC72
                                endif

		                        INSN_181D3BC23:
		                        ProjectM.Tiles.PlacementTypeData replaces = this.Replaces
		                        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags3 = this.Replaces.FloorFlags

		                        System.String string7 = System.String.Format("Replaces={0} ", string6) //(String format, Object arg0)

		                        System.String string8 = System.String.Concat(string6, string7) //(String str0, String str1)

		                        INSN_181D3BC72:

		                        if (this.AttachesTo != 0)
                                    goto INSN_181D3BCD0
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BCD0
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BCD0
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BCD0
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BCD0
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BCD0
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BCD0
                                endif

		                        if ( != 0)
                                    goto INSN_181D3BCD0
                                endif
		                        return string8

		                        INSN_181D3BCD0:

		                        System.String string9 = System.String.Format("AttachesTo={0} ", string8) //(String format, Object arg0)

		                        System.String string10 = System.String.Concat(string8, string9) //(String str0, String str1)
		                        return string10


