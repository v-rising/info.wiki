Type: QueryExtensions


	Generated Pseudocode:

	Declaring Type: QueryExtensions
	static Unity.Collections.NativeArray`1<Unity.Entities.Entity> ToEntityArrayAsync(Unity.Entities.EntityQuery query, Unity.Collections.Allocator allocator, Unity.Jobs.JobHandle& injectIntoDependency)
		ulong local3 = 0

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArrayAsync(allocator, injectIntoDependency) //(Allocator allocator, JobHandle& jobhandle)
		query.__impl = constant5

		[instruction error - managed method being called is null]
		il2cppMethodInfo. = constant8
		return query


