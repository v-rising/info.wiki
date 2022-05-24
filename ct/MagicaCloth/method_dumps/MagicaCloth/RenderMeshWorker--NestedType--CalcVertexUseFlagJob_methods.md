Type: CalcVertexUseFlagJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker/CalcVertexUseFlagJob
	System.Void Execute(System.Int32 rmindex)
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> local2 = this.renderMeshInfoList
		ulong local3 = 0
		System.Int64 local4 = rmindex * 136

		if (this > 1)

		    if (constant3 > 0)

		        if (this > constant5)
		            ulong local5 = 0
		            Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> local6 = this.sharedRenderMeshInfoList

		            if (local6 > 0)
		                System.Int64 local7 = 0x10000
		                local6 += local5
		                System.Void* local8 = local6.m_Buffer
		                ulong local9 = 0
		                Unity.Collections.NativeArray`1<System.UInt32> local10 = this.renderVertexFlagList
		                System.Int64 local11 = 0x10000000

		                if ( > local11)
		                    ulong local12 = 0

		                    [instruction error - managed method being called is null]
		                    ulong local13 = 0
		                    System.Void* local14 = local10.m_Buffer

		                    [instruction error - managed method being called is null]
		                    ulong local15 = 0

		                    [instruction error - managed method being called is null]
		                    ulong local16 = 0
		                    System.Void* local17 = local10.m_Buffer

		                    [instruction error - managed method being called is null]
		                    Unity.Collections.NativeArray`1<System.UInt32> local18 = this.sharedChildVertexInfoList
		                    ulong local19 = 0

		                    System.Int32 local20 = MagicaCloth.DataUtility.Unpack4_28Hi()
		                    ulong local21 = 0

		                    System.Int32 local22 = MagicaCloth.DataUtility.Unpack4_28Low()
		                    ulong local23 = 0
		                    System.Int64 local24 = local16 * 75
		                    ulong local25 = 0
		                    System.Int64 local26 = 0x51EB851F
		                    //Looks like there should be an integer division here but the divisor couldn't be resolved.
		                    local27 += local27

		                    if (local16 > 0)
		                        Unity.Collections.NativeArray`1<System.Byte> local28 = this.virtualVertexUseList
		                        ulong local29 = 0
		                        System.Void* local30 = local10.m_Buffer
		                        local30 += local22
		                        System.Int64 local31 = local30 * 44
		                         += local17
		                        Unity.Collections.NativeArray`1<System.Byte> local32 = this.virtualVertexFixList
		                        local23 += 1
		                        local25 += 1
		                        local29 += 1
		                        local31 += 44
		                    endif
                            

		                    if (local16 != local25)
                                goto INSN_185E019B6
                            endif
		                endif
                        
		                local7 += local7
		                local9 += 1
		                Unity.Collections.NativeArray`1<System.UInt32> local33 = this.renderVertexFlagList
		                local33.m_Buffer = 

		                if (local9 != 4)
                            goto INSN_185E01A62
                        endif
		                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> local34 = this.sharedRenderVertices
		                 += local5
		                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> local35 = this.renderPosList
		                local35.m_Length = 0
		                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> local36 = this.sharedRenderNormals
		                 += constant18
		                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> local37 = this.renderNormalList
		                local8 += local8
		                  = local11.
		                local37.m_Length = 0
		                Unity.Collections.NativeArray`1<Unity.Mathematics.float4> local38 = this.sharedRenderTangents
		                Unity.Collections.NativeArray`1<Unity.Mathematics.float4> local39 = this.renderTangentList
		                local39.m_Buffer = 

		                INSN_185E01A62:

		                if ( <= 0)
                            goto INSN_185E01B5A
                        endif
		                local39 += local5
		                System.Void* local40 = local39.m_Buffer
		                Unity.Collections.NativeArray`1<System.Int32> local41 = this.sharedBonesPerVertexStartList
		                local41 += constant18
		                System.Void* local42 = local41.m_Buffer
		                local41 += constant18
		                System.Void* local43 = local41.m_Buffer
		                Unity.Collections.NativeArray`1<System.Byte> local44 = this.sharedBonesPerVertexList

		                if ( == 0)
                            goto INSN_185E01B13
                        endif

		                if (local5 == 0)
                            goto INSN_185E01B53
                        endif
		                ulong local45 = 0
		                local42 -= local43
		                Unity.Collections.NativeArray`1<UnityEngine.BoneWeight1> local46 = this.sharedBoneWeightList
		                ulong local47 = 0

		                [instruction error - managed method being called is null]
		                Unity.Collections.NativeArray`1<UnityEngine.BoneWeight1> local49 = this.renderBoneWeightList
		                local45 += 1

		                INSN_185E01B13:

		                if (local5 == 0)
                            goto INSN_185E01B53
                        endif
		                Unity.Collections.NativeArray`1<UnityEngine.BoneWeight1> local50 = this.renderBoneWeightList
		                local47 -= local43
		                ulong local51 = 0
		                local47 -= local50
		                Unity.Collections.NativeArray`1<UnityEngine.BoneWeight1> local52 = this.sharedBoneWeightList
		                local52 += local47
		                local51 += 1
		                local49.m_Buffer = local50

		                INSN_185E01B53:

		                INSN_185E01B5A:
		                local5 += 1
		                Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> local53 = this.renderMeshInfoList
		            endif
                    
		            local2.m_Buffer = this


