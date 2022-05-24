Type: WallpaperUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.WallpaperUtility
	static System.Byte GetCurrentMeshVariationIndex(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.ObjectSplits splitsPerStyle, ProjectM.WallpaperOrientation targetOrientation)

		if (splitsPerStyle != constant6)

		    if (splitsPerStyle == constant7)

		        ProjectM.Wallpaper_TwoSplits componentData = .GetComponentData<ProjectM.Wallpaper_TwoSplits>(entity) //(Entity entity)

		        if (targetOrientation == constant9)
		        else

		            if (targetOrientation == constant11)
		            else

		                if (splitsPerStyle == constant13)

		                    ProjectM.Wallpaper_FourSplits componentData2 = .GetComponentData<ProjectM.Wallpaper_FourSplits>(entity) //(Entity entity)

		                    if (splitsPerStyle != constant13)

		                        if (splitsPerStyle != constant13)

		                            if (splitsPerStyle != constant13)

		                                if (targetOrientation == constant15)
		                                else
		                                else
		                                else
		                                else
		                                else

		                                    ProjectM.Wallpaper_NotSplit componentData3 = .GetComponentData<ProjectM.Wallpaper_NotSplit>(entity) //(Entity entity)
		                                endif
                                        
		                                return componentData3



	Generated Pseudocode:

	Declaring Type: ProjectM.WallpaperUtility
	static ProjectM.WallpaperOrientation GetOrientationForRotation(System.Single rotation, ProjectM.ObjectSplits splitsPerStyle)

		if (splitsPerStyle != constant1)

		    if (Math != 1)

		        if (Math == 1)

		            if (Math == 1)
                        goto INSN_182727376
                    endif
		        else
		        endif
                

		        if (splitsPerStyle != constant14)
                    goto INSN_1827273A7
                endif

		        if (constant10 == 0)
                    goto INSN_1827273E7
                endif

		        if (constant10 != 1)
                    goto INSN_1827273DA
                endif
		        System.Int64 local5 = 3
		        return local5

		        INSN_1827273A7:

		        if (splitsPerStyle != constant18)
                    goto INSN_1827273DA
                endif

		        if (constant10 == 0)
                    goto INSN_1827273E7
                endif

		        if (constant10 == 0)
                    goto INSN_1827273CD
                endif

		        if (constant10 == 0)
                    goto INSN_18272739A
                endif

		        if (constant10 != 1)
                    goto INSN_1827273DA
                endif
		        return splitsPerStyle

		        INSN_1827273CD:
		        System.Int64 local6 = 2
		        return local6

		        INSN_1827273DA:
		        ulong local7 = 0
		        return local7
		    endif
            
		    System.Int64 local8 = 1
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.WallpaperUtility
	static System.Int32 GetOrientationIndex(ProjectM.ObjectSplits objectSplits, ProjectM.WallpaperOrientation orientation)

		if (objectSplits == constant7)

		    if (objectSplits == constant7)
                goto INSN_182727535
            endif

		    if (objectSplits != constant7)

		        if (objectSplits != constant7)

		            if (orientation == constant8)
		                return "Mismatching combo {0}, {1}"
		            endif
                    
		            System.Int64 local2 = 2
		            return local2

		            if (orientation == constant11)
                        goto INSN_182727535
                    endif

		            if (orientation == constant12)
		            endif
                    
		            System.Int64 local3 = 1
		            return local3

		            if (orientation == constant14)
                        goto INSN_182727535
                    endif
		        endif
                

		        System.String string = System.String.Format("Mismatching combo {0}, {1}", "Mismatching combo {0}, {1}", "Mismatching combo {0}, {1}") //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogWarning(string) //(Object message)

		        INSN_182727535:
		        ulong local7 = 0
		        return local7


