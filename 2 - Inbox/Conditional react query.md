#react

**enabled**
```
// use enabled 
// for manually calling the api -> enabled : false
// if the api call is to be made if a certain variable exist/true -> enabled : dependent_variable

const {data,isLoading,refetch} = useQuery ({
	queryKey : [''],
	queryFn : ()=>{},
	enabled : false,
		OR
	enabled : !!dependent_variable,
})

// call it manually by using `refetch`
const onClick = ()=>{refetch()}

```

**queryClient.fetchQuery**
```

const queryClient = useQueryClient();

const onClick = ()=>{
const data = await queryClient.fetchQuery({
	queryKey,
	queryFn,
	staleTime : 1000
})
}
```

