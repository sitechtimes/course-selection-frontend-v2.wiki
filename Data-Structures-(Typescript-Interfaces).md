This page goes over how data is saved + Typescript interfaces. Each store has their own corresponding interface and will have accompanying sample data for easier understanding on how data fetched from the backend is structured. For information on what the data in each store is used for

- Stores
   - User 
   - Guidance
   - Student
   - Survey
- 

## Stores
### User Store
The user store's state takes the form of this interface:
```typescript
export interface user {
    first_name: string
    last_name: string
    email: string
    userType: account_type
    isLoggedIn: boolean
    access_token: string
    refresh_token: string
    loading: boolean
}
```

Data saved in the userStore may look like this:
```javascript
    first_name: "",
    last_name: "",
    email: "",
    userType: null,
    isLoggedIn: false,
    access_token: "",
    refresh_token: "",
    loading: false,
```
