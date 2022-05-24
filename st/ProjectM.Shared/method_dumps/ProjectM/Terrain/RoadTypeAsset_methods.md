Type: RoadTypeAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RoadTypeAsset
	static System.Void GetEdgeVisualizationData(ProjectM.Terrain.RoadTypeAsset roadType1, ProjectM.Terrain.RoadTypeAsset roadType2, UnityEngine.Color& edgeColor, System.Single& width)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(roadType1, local5) //(Object x, Object y)

		if (boolean == False)
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(roadType2, local8) //(Object x, Object y)

		    if (boolean2 == False)
		        ProjectM.Terrain.RoadType roadType = roadType1.RoadType
		        ProjectM.Terrain.RoadType roadType2 = roadType2.RoadType

		        if (roadType != constant23)

		            if (roadType2 != constant24)

		                if (roadType != constant25)

		                    if (roadType2 != constant26)

		                        UnityEngine.Debug.LogError("RoadType not implemented!") //(Object message)
		                    endif
                            
		                    ulong local13 = 0

		                    if (local13 == roadType1.RoadType)
                                goto INSN_181215B98
                            endif

		                    if (local13 == roadType2.RoadType)
                                goto INSN_181215B76
                            endif

		                    UnityEngine.Debug.LogError("RoadType Edge Handling not implemented!") //(Object message)

		                    UnityEngine.Color magenta = UnityEngine.Color.magenta
		                    edgeColor.r = constant41
		                else

		                    INSN_181215B76:
		                    UnityEngine.Color editorColor = roadType2.EditorColor
		                    edgeColor.r = editorColor
		                    System.Single roadWidth = roadType2.RoadWidth
		                    width.m_value = roadWidth
		                endif
                        
		                return

		                INSN_181215B98:
		                edgeColor.r = editorColor
		            endif
                    

		            UnityEngine.Color magenta2 = UnityEngine.Color.magenta
		            edgeColor.r = constant47
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RoadTypeAsset
	static ProjectM.Terrain.RoadType GetEdgeType(ProjectM.Terrain.RoadType type1, ProjectM.Terrain.RoadType type2)

		if (type1 != constant5)

		    if (type2 != constant6)

		        if (type1 != constant7)

		            if (type2 != constant8)

		                UnityEngine.Debug.LogError("RoadType not implemented!") //(Object message)
		            endif
                    
		            ulong local3 = 0
		            return local3
		        endif
                
		        return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RoadTypeAsset
	System.Void .ctor()

		base..ctor()
		return


