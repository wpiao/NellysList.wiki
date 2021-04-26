# GraphQL Research (Client-side)

## Required dependencies  
- `@apollo/client`: contains everything that needed to set up Apollo Client.
- `graphql`: provides logic for parsing GraphQL queries.  

## Connect Apollo client to React  
```JavaScript
import React from 'react';
import { ApolloClient, InMemoryCache } from '@apollo/client';
import { AplloProvider } from '@apollo/client/react';

// step 1: Create a client
const client = new ApolloClient({ 
  uri: <GraphQL server's URL>, 
  cache: new InMemoryCache()
 });

// step 2: Use `ApolloProvider` to wrap the top-level component
<ApolloProvider client={client}>
  <App />
</ApolloProvider>
```

## Request data
```JavaScript
import { useQuery, gql } from '@apollo/client';

const GET_ADS = gql`
  query GetAds {
    ads {
      id
      title
      price
      description
      photo
      condition
      email
      zipCode
    }
  }
`;

function Home() {
  const { loading, error, data } = useQuery(GET_ADS);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error :(</p>;

  // use data as needed
}
```

## Resources  
- https://www.apollographql.com/docs/react/get-started/