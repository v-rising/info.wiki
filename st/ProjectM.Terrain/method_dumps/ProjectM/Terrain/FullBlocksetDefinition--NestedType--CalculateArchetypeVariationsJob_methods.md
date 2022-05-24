Type: CalculateArchetypeVariationsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/CalculateArchetypeVariationsJob
	System.Void Execute(System.Int32 persistentIndex)
		ulong local2 = 0
		ulong local3 = 0

		T item = .Item
		  = .
		  = .
		  = .

		if (constant13 != 0)
		    System.Int32 100 = 100
		    System.Int32 2 = 2

		    ..ctor(100, 2) //(Int32 capacity, Allocator allocator)

		    ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype.CalculateBlockArchetypes()

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray(100) //(Allocator allocator)

		    if (nativeArray > 0)
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		        ulong local10 = 0

		        ProjectM.Terrain.CornerCaseType cornerCaseType = ProjectM.Terrain.CornerCaseExtensions.ToCornerCaseType()

		        if (persistentIndex != 0)

		            if (cornerCaseType != 0)

		                ProjectM.Terrain.FullBlocksetDefinition/CalculateArchetypeVariationsJob.CalculateLowestLevel()

		                ProjectM.Terrain.FullBlocksetDefinition/CalculateArchetypeVariationsJob.CalculateLowestLevel()

		                ProjectM.Terrain.FullBlocksetDefinition/CalculateArchetypeVariationsJob.CalculateLowestLevel()

		                ProjectM.Terrain.FullBlocksetDefinition/CalculateArchetypeVariationsJob.CalculateLowestLevel()

		                if (cornerCaseType == 0)
		                else

		                    System.Boolean boolean = .Contains(local10) //(T item)
		                    System.Boolean local17 = boolean == False
		                endif
                        

		                if (boolean != False)
                            goto INSN_1811E639F
                        endif

		                INSN_1811E639F:

		                System.Boolean boolean2 = .Contains(local10) //(T item)
		                System.Boolean local19 = boolean2 == False

		                if ( != 0)
                            goto INSN_1811E63E9
                        endif

		                INSN_1811E63E9:

		                System.Boolean boolean3 = .Contains(local10) //(T item)
		                System.Boolean local21 = boolean3 == False

		                if (local3 != 0)
                            goto INSN_1811E6438
                        endif

		                INSN_1811E6438:

		                System.Boolean boolean4 = .Contains(local10) //(T item)
		                System.Boolean local25 = boolean4 == False
		                System.Int64 local26 = 1

		                if (local25 != False)
                            goto INSN_1811E6808
                        endif

		                System.Boolean boolean5 = ProjectM.Terrain.CornerCaseExtensions.TryGetCornerValueArchetype()

		                if (boolean5 == False)
                            goto INSN_1811E6808
                        endif

		                if (boolean5 == True)
                            goto INSN_1811E650A
                        endif
		                local26 += local3

		                INSN_1811E650A:

		                if ( == 0)
                            goto INSN_1811E6538
                        endif

		                if (boolean5 == True)
                            goto INSN_1811E6538
                        endif
		                local26 += local3

		                INSN_1811E6538:

		                if ( == 0)
                            goto INSN_1811E6563
                        endif

		                if (boolean5 == True)
                            goto INSN_1811E6563
                        endif
		                local26 += local3

		                INSN_1811E6563:

		                if (local3 == 0)
                            goto INSN_1811E658E
                        endif

		                if (boolean5 == True)
                            goto INSN_1811E658E
                        endif
		                local26 += local3

		                INSN_1811E658E:
		                ulong local31 = 0

		                local26..ctor()

		                System.Boolean boolean6 = ProjectM.Terrain.CornerCaseExtensions.TryGetCornerValueArchetype()

		                if (boolean6 == False)
                            goto INSN_1811E68BA
                        endif

		                System.UInt16 item2 = local26.Item

		                System.UInt16 item3 = local26.Item

		                System.UInt16 item4 = local26.Item

		                System.UInt16 item5 = local26.Item

		                local26.Enqueue()

		                INSN_1811E6808:
		            endif
                    
		            local3 += 1
		            persistentIndex += 172
		        endif
                
		    endif
            
		    return

		    INSN_1811E68BA:
		    System.Exception exception = new System.Exception()

		    exception..ctor("WHAT?!?") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/CalculateArchetypeVariationsJob
	static System.Void CalculateLowestLevel(ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel data, System.Int32& lowestLevel)

		if ( != 0)
		      = data.

		    if ( != 2)
		        lowestLevel.m_value = 0
		    endif
            
		    return


