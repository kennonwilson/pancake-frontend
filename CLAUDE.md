# Pancake Frontend Coding Standards

## Tech Stack
- **Framework**: Next.js (React 17)
- **Web3**: ethers.js, @web3-react, @pancakeswap/sdk
- **State Management**: Redux Toolkit
- **Styling**: Styled Components
- **API**: GraphQL (Apollo/GraphQL Request), SWR

## Build & Development
- `yarn install`: Install dependencies
- `yarn dev`: Start Next.js development server
- `yarn build`: Build for production
- `yarn test`: Run Jest tests
- `yarn lint`: Run ESLint

## Web3 Integration
- Smart contract ABIs are in `src/config/abi/`.
- Typechain is used for generating TypeScript types from ABIs (`yarn typechain`).
- Use custom hooks in `src/hooks/` for blockchain interactions.

## Coding Style
- Use Functional Components.
- Strict TypeScript usage for Web3 interactions.
- Styled components should be colocated or in a `styles.ts` file near the component.
