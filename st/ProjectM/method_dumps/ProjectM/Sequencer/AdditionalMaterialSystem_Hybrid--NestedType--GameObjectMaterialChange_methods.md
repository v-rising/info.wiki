Type: GameObjectMaterialChange


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange
	System.Int32 CompareTo(ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange other)

		System.Int32 instanceID = .GetInstanceID()

		System.Int32 instanceID2 = .GetInstanceID()

		System.Int32 int32 = .CompareTo(instanceID2) //(Int32 value)

		if (int32 == 0)
		    System.Int32 importance = this.Importance

		    System.Int32 int322 = .CompareTo(importance) //(Int32 value)
		endif
        
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange
	System.String ToString()
		System.Int32 rendererMask = this.RendererMask

		System.String string = System.String.Format()
		System.Object[] local5 = new System.Object[5]
		System.Int32 importance = this.Importance

		if (local5 != 0)

		    if (local5 == 0)
                goto INSN_18470DDEE
            endif
		endif
        
		local5[0] = local5
		System.Boolean copyNormalMap = this.CopyNormalMap

		if (copyNormalMap == False)
            goto INSN_18470DCA4
        endif

		if (copyNormalMap == False)
            goto INSN_18470DE0E
        endif

		INSN_18470DCA4:
		local5[1] = copyNormalMap
		System.Boolean copyBaseMap = this.CopyBaseMap
		copyNormalMap = copyBaseMap

		if (copyBaseMap == False)
            goto INSN_18470DCFC
        endif

		if (copyBaseMap == False)
            goto INSN_18470DE2E
        endif

		INSN_18470DCFC:
		local5[2] = copyNormalMap
		Unity.Entities.Entity entity = this.Entity

		if (entity == 0)
            goto INSN_18470DD4F
        endif

		if (entity == 0)
            goto INSN_18470DE4E
        endif

		INSN_18470DD4F:
		local5[3] = entity
		Unity.Entities.Entity additionalFakeEntity = this.AdditionalFakeEntity

		if (additionalFakeEntity == 0)
            goto INSN_18470DDA2
        endif

		if (additionalFakeEntity == 0)
            goto INSN_18470DE6E
        endif

		INSN_18470DDA2:
		local5[4] = additionalFakeEntity

		System.String string2 = System.String.Format("Importance: {0} CopyNormalMap: {1} CopyBaseMap: {2} Entity: {3} EntityToAssociateTo: {4}", local5) //(String format, Object[] args)

		System.String string3 = System.String.Concat(string, string2) //(String str0, String str1)
		return string3
		throw new System.NullReferenceException()

		INSN_18470DDEE:

		INSN_18470DE0E:

		INSN_18470DE2E:

		INSN_18470DE4E:

		INSN_18470DE6E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange
	System.Boolean Equals(ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange other)
		System.Int32 rendererMask = other.RendererMask
		System.Int32 version = other.Entity.Version

		System.Boolean boolean = System.Object.Equals()

		if (boolean != False)
		    UnityEngine.Material material = this.Material
		    System.Int32 rendererMask2 = other.RendererMask
		    System.Int32 version2 = other.Entity.Version

		    System.Boolean boolean2 = System.Object.Equals()

		    if (boolean2 != False)
		        System.Int32 version3 = other.Entity.Version
		        System.Int32 rendererMask3 = other.RendererMask

		        if (this.RendererMask == rendererMask3)
		            System.Int32 rendererMask4 = other.RendererMask

		            if (this.Importance == rendererMask4)

		                if (this.CopyNormalMap == rendererMask4)

		                    if (this.CopyBaseMap == rendererMask4)
		                        System.Int32 rendererMask5 = other.RendererMask

		                        System.Boolean boolean3 = .Equals()

		                        if (boolean3 != False)
		                            System.Int32 version4 = other.Entity.Version

		                            System.Boolean boolean4 = .Equals()
		                            return boolean4
		                        endif
                                
		                        ulong local22 = 0
		                        return local22



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local4 = obj
		        local5 = obj
		        local6 = obj

		        System.Boolean boolean = this.Equals()
		        return boolean
		    endif
            
		    ulong local8 = 0
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange
	System.Int32 GetHashCode()

		System.Boolean boolean = UnityEngine.Object.op_Inequality()
		ulong local4 = 0

		if (boolean != False)
		    //UNKNOWN CLASS OFFSET READ HERE
		      = boolean.
		else
		endif
        
		UnityEngine.Material material = this.Material
		ulong local7 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(material, local7) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18470DAC6
        endif
		UnityEngine.Material material2 = this.Material

		System.Int32 hashCode = material2.GetHashCode()

		INSN_18470DAC6:

		System.Int32 hashCode2 = .GetHashCode()

		System.Int32 hashCode3 = .GetHashCode()
		System.Int64 local17 = local4 * 397
		System.Int64 local18 = local17 * 397
		System.Int64 local19 = local18 * 397
		System.Int64 local20 = local19 * 397
		System.Int64 local21 = local20 * 397
		System.Int64 local22 = local21 * 397
		System.Int64 local23 = local22 * 397
		return local23
		throw new System.NullReferenceException()


