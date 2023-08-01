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