This page goes over how data is saved + Typescript interfaces. Each store has their own corresponding interface and will have accompanying sample data for easier understanding on how data fetched from the backend is structured. 
- Stores
   - User 
   - Guidance
   - Student
   - Survey
- 

## Stores
### User Store
```typescript
export interface user {
    first_name: string
    last_name: string
    email: string
    grade?: grade
    userType: account_type
    isLoggedIn: boolean
    access_token: string
    refresh_token: string
    loading: boolean
}
```