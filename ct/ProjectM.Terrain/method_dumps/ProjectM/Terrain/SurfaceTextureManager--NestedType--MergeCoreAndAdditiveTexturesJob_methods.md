Type: MergeCoreAndAdditiveTexturesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/MergeCoreAndAdditiveTexturesJob
	System.Void Execute()

		if (this.UseAdditiveEditorEnabledStates == False)

		    if (constant2 > 0)
		        Unity.Collections.NativeArray`1<System.UInt32> additiveControlColors = this.AdditiveControlColors
		        Unity.Collections.NativeArray`1<System.UInt32> baseIndexes = this.BaseIndexes
		        baseIndexes -= additiveControlColors
		        Unity.Collections.NativeArray`1<System.UInt32> additiveIndexes = this.AdditiveIndexes
		        additiveIndexes -= additiveControlColors
		        Unity.Collections.NativeArray`1<System.UInt32> targetIndexColors = this.TargetIndexColors
		        targetIndexColors -= additiveControlColors

		        if (constant4 == 0xFFFFFFFFFFFFFFFF)
		        else
		        endif
                
		        Unity.Collections.NativeArray`1<System.UInt32> targetControlColors = this.TargetControlColors
		        this.ExpectedLength = constant4
		        targetIndexColors.m_Buffer = 

		        if (constant4 == 0xFFFFFFFFFFFFFFFF)
		            return
		        endif
                

		        if (constant2 <= 0)
                    goto INSN_1828BC749
                endif
		        Unity.Collections.NativeArray`1<System.Boolean> additiveEditorEnabledStates = this.AdditiveEditorEnabledStates
		        ulong local8 = 0

		        if (constant13 != 0)
		        else
		            System.Int64 local10 = 56
		        endif
                
		        local8.m_value = local10

		        if (constant15 == 0)
                    goto INSN_1828BC72E
                endif

		        INSN_1828BC72E:
		        System.Int64 local13 = 1
		        Unity.Collections.NativeArray`1<System.UInt32> targetIndexColors2 = this.TargetIndexColors
		        additiveEditorEnabledStates += 1
		        local8.m_value = local13
		        local8 += 4

		        if (constant15 == 0)
		        endwhile
                
		        goto INSN_1828BC710
                
		        return


