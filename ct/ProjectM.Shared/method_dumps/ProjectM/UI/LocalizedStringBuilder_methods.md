Type: LocalizedStringBuilder


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizedStringBuilder
	ProjectM.UI.LocalizedStringBuilderBase Convert(Unity.Entities.EntityManager dstManager, Unity.Entities.Entity entity, UnityEngine.Object sourceObject)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.UI.LocalizedStringBuilderParameter>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.UI.LocalizedStringBuilderParameter> dynamicBuffer = .AddBuffer<ProjectM.UI.LocalizedStringBuilderParameter>()
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.UI.LocalizedStringBuilderParameter> buffer = .GetBuffer<ProjectM.UI.LocalizedStringBuilderParameter>()

		System.Int32 length = .Length
		  = dstManager.
		ulong local10 = 0
		System.Int32 32 = 32
		ulong local11 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local10.

		Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit(local11) //(String b)
		  = dstManager.
		  = fixedString128.
		System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		ulong local21 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		System.String value = local21.GetValue(local10) //(Object sourceObject)

		Unity.Collections.FixedString128 fixedString1282 = Unity.Collections.FixedString128.op_Implicit(local21) //(String b)
		System.Int64 local26 = 2
		  = fixedString1282.
		System.Byte byte00142 = fixedString1282.bytes.offset0080.byte0014
		System.Int32 128 = 128

		if (local21 == 0)

		    System.Int32 int32 = .Add(local26) //(T elem)
		      = dstManager.
		    local10 += 1
		     += 8
		endwhile
        
		  = dstManager.
		this. = byte00142
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizedStringBuilder
	System.Void .ctor()

		base..ctor()
		return


