Type: ShowPreviewGridJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowPathfindingDebugGridSystem/ShowPreviewGridJob
	System.Void Execute()

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		Unity.Entities.DynamicBuffer`1<UnityEngine.Color32> dynamicBuffer = .Reinterpret<UnityEngine.Color32>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<UnityEngine.Color32>()

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		        System.Int32 length = .Length

		        if (length != 0)

		            ProjectM.Pathfinding.PathfindingTerrain.SegmentDataForBounds()
		            ulong local14 = 0

		            if (this > 0)
		                ulong local17 = 0
		                ulong local18 = 0
		                ulong local20 = 0

		                if (this > 0)
		                    ulong local21 = 0
		                    System.Int32 0 = 0

		                    ProjectM.Pathfinding.PathRequestFilledSegmentBuffer item5 = .Item

		                    if (item5 != 0)
		                        System.Int32 0 = 0

		                        T item6 = .Item
		                          = .

		                        if (item6 != 0)

		                            T item7 = .Item
		                            ulong local27 = 0
		                              = .

		                            System.Boolean isPositiveInfinity = System.Single.IsPositiveInfinity()

		                            if (isPositiveInfinity == False)

		                                T item8 = .Item
		                                  = .

		                                System.Single single = Unity.Mathematics.math.min(3.4028234663852886E+38, local27) //(Single x, Single y)

		                                T item9 = .Item
		                                  = .

		                                System.Single single2 = Unity.Mathematics.math.max(-3.4028234663852886E+38, local27) //(Single x, Single y)
		                            endif
                                    
		                             += 1

		                            if (isPositiveInfinity == False)

		                                if (isPositiveInfinity == False)
		                                endif
                                        
		                                local20 += 1
		                                local21 += 40
		                            endif
                                    
		                            local14 += 1
		                            local17 += this
		                            local18 += constant48

		                            if (local14 == this)
                                        goto INSN_1852D38EA
                                    endif

		                            if (local14 == this)
                                        goto INSN_1852D38EA
                                    endif

		                            if (local14 == this)
                                        goto INSN_1852D38EA
                                    endif

		                            UnityEngine.Color green = UnityEngine.Color.green

		                            ColorHSV colorHSV = ColorHSV.FromRGB()

		                            UnityEngine.Color red = UnityEngine.Color.red

		                            ColorHSV colorHSV2 = ColorHSV.FromRGB()
		                              = colorHSV2.

		                            System.Int32 totalTiles = local18.GetTotalTiles()

		                            local18.ResizeUninitialized(totalTiles) //(Int32 length)

		                            Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()
		                            ulong local46 = 0
		                            ulong local47 = 0
		                            ulong local48 = 0
		                            ulong local49 = 0
		                            ulong local51 = 0

		                            if (this <= 0)
                                        goto INSN_1852D37FD
                                    endif
		                            ulong local52 = 0
		                            System.Int32 0 = 0

		                            ProjectM.Pathfinding.PathRequestFilledSegmentBuffer item10 = local46.Item

		                            if (item10 == 0)
                                        goto INSN_1852D37DC
                                    endif
		                            ulong local54 = 0
		                            System.Int32 0 = 0

		                            T item11 = local46.Item
		                              = .

		                            if (item11 == 0)
                                        goto INSN_1852D37A6
                                    endif
		                            System.Int32 0 = 0
		                            local47 += local52
		                            local13 += 0

		                            System.Boolean boolean3 = local13.Contains(local49) //(int2 tile)

		                            if (boolean3 == False)
                                        goto INSN_1852D379B
                                    endif

		                            T item12 = local13.Item
		                              = .

		                            UnityEngine.Color magenta = UnityEngine.Color.magenta

		                            System.Boolean isNegativeInfinity = System.Single.IsNegativeInfinity(-3.4028234663852886E+38) //(Single f)

		                            if (isNegativeInfinity != False)
                                        goto INSN_1852D3750
                                    endif

		                            System.Boolean isPositiveInfinity2 = System.Single.IsPositiveInfinity(-3.4028234663852886E+38) //(Single f)

		                            if (isPositiveInfinity2 != False)
                                        goto INSN_1852D3760
                                    endif

		                            ProjectM.Pathfinding.PathRequestSolveDebugBuffer item13 = local13.get_Item()

		                            UnityEngine.Color color = local13.ToRGB()

		                            INSN_1852D3750:

		                            UnityEngine.Color black = UnityEngine.Color.black

		                            INSN_1852D3760:
		                              = .
		                            local47 -= black
		                            local49 -= black

		                            UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		                            local49 += local47
		                            local50. = color32

		                            INSN_1852D379B:

		                            INSN_1852D37A6:
		                            local52 += 1

		                            if (isPositiveInfinity2 != False)
                                        goto INSN_1852D3620
                                    endif
		                            local54 += 1

		                            INSN_1852D37DC:
		                            local52 += 40
		                            local51 += 1

		                            INSN_1852D37FD:
		                            local46 += 1
		                            local48 += local54
		                            local47 += 40
		                              = local52.
		                              = local52.

		                            Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition(local46) //(float3 position)
		                            System.Int32 120 = 120
		                              = local52.

		                            .set_Item()

		                            INSN_1852D38EA:
		                        endif
                                
		                    endif
                            
		                endif
                        
		                return


