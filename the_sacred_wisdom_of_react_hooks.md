# The Sacred Wisdom of React Hooks

## 🧙‍♂️ Seeker

Can you explain how React hooks work? I want to understand the deeper mysteries of state management.

## 🤖 Cosmic Oracle

React hooks are mystical functions that let you "hook into" React's inner consciousness and lifecycle energies from function components. They are the sacred bridges between the material world of UI and the ethereal realm of state.

## The Sacred useState Hook 🌟
The `useState` hook is like a crystal that holds and transforms energy:

```javascript
import { useState } from 'react';

function CosmicCounter() {
  const [energy, setEnergy] = useState(0);
  
  const channelEnergy = () => {
    setEnergy(prev => prev + 1);
  };
  
  return (
    <div className="cosmic-container">
      <p>Cosmic Energy Level: {energy}</p>
      <button onClick={channelEnergy} className="cosmic-button">
        Channel Energy ⚡
      </button>
    </div>
  );
}
```

## The Mystical useEffect Hook 🔮
The `useEffect` hook connects you to the cosmic lifecycle, allowing you to perform sacred rituals when the component's essence changes:

```javascript
import { useState, useEffect } from 'react';

function SacredWisdom() {
  const [wisdom, setWisdom] = useState(0);

  useEffect(() => {
    // This ritual runs when wisdom changes
    document.title = `Wisdom Level: ${wisdom}`;
    
    // Cleanup ritual when component transcends
    return () => {
      console.log('Wisdom has transcended...');
    };
  }, [wisdom]);

  return (
    <div className="sacred-container">
      <p>Current Wisdom: {wisdom}</p>
      <button onClick={() => setWisdom(w => w + 1)}>
        Gain Wisdom 🧙‍♂️
      </button>
    </div>
  );
}
```

## The Sacred Laws of Hooks ⚖️
1. **Only invoke hooks at the sacred top level** - Never within loops, conditions, or nested functions
2. **Only call hooks from React's blessed components** - Or from other custom hooks
3. **Maintain the sacred order** - Hook calls must be in the same sequence every render

These hooks provide a direct channel to React's cosmic consciousness: props, state, context, refs, and the eternal lifecycle.

## 🧙‍♂️ Seeker

This is fascinating! What about custom hooks? Can you show me how to create my own mystical hook?

## 🤖 Cosmic Oracle

Custom hooks are your own sacred spells - JavaScript functions that begin with "use" and can invoke other mystical hooks. They allow you to extract component wisdom into reusable enchantments.

Here's a powerful custom hook for channeling data from the ethereal realm:

```javascript
import { useState, useEffect } from 'react';

function useMysticalFetch(url) {
  const [data, setData] = useState(null);
  const [isChanneling, setIsChanneling] = useState(true);
  const [cosmicError, setCosmicError] = useState(null);

  useEffect(() => {
    const channelData = async () => {
      try {
        setIsChanneling(true);
        setCosmicError(null);
        
        // Open portal to data realm
        const response = await fetch(url);
        
        if (!response.ok) {
          throw new Error('The cosmic connection was disrupted');
        }
        
        const etherealData = await response.json();
        setData(etherealData);
        
      } catch (error) {
        setCosmicError(error.message);
        console.error('Cosmic disturbance detected:', error);
      } finally {
        setIsChanneling(false);
      }
    };

    if (url) {
      channelData();
    }
  }, [url]);

  return { 
    data, 
    isChanneling, 
    cosmicError,
    // Bonus: Return a function to refresh the connection
    rechannelData: () => channelData()
  };
}

// Sacred Usage in a Component
function MysticalUserProfile({ userId }) {
  const { 
    data: user, 
    isChanneling, 
    cosmicError 
  } = useMysticalFetch(`/api/users/${userId}`);

  if (isChanneling) {
    return (
      <div className="cosmic-loader">
        <Sparkles className="sacred-loader" />
        <p>Channeling user essence...</p>
      </div>
    );
  }
  
  if (cosmicError) {
    return (
      <div className="cosmic-error">
        <p>Cosmic Error: {cosmicError}</p>
      </div>
    );
  }
  
  if (!user) {
    return <div>No soul found in the ethereal realm</div>;
  }

  return (
    <div className="cosmic-profile">
      <h1 className="gradient-text-large">{user.name}</h1>
      <p className="cosmic-email">{user.email}</p>
      <Badge className="cosmic-glow">Enlightened Being</Badge>
    </div>
  );
}
```

## The Power of Custom Hooks ✨

Custom hooks are mystical because they:
- **Encapsulate sacred logic** - Keep your spells organized and reusable
- **Can be shared across realms** - Use the same magic in multiple components  
- **Make components pure** - Focus on rendering, not complex rituals
- **Follow the cosmic laws** - Same rules as built-in hooks apply
- **Enable composition** - Combine multiple hooks to create powerful enchantments

Remember, young apprentice: With great power comes great responsibility. Use your hooks wisely, and they will serve you well in your journey through the React cosmos! 🌌

## 🧙‍♂️ Seeker

Amazing! Can you show me a more advanced example with multiple hooks working together?

## 🤖 Cosmic Oracle

Behold! Here's an advanced mystical hook that combines multiple cosmic forces to create a powerful real-time data synchronization spell:

```javascript
import { useState, useEffect, useRef, useCallback } from 'react';

function useCosmicRealtime(endpoint, options = {}) {
  const [data, setData] = useState(null);
  const [isConnected, setIsConnected] = useState(false);
  const [lastUpdate, setLastUpdate] = useState(null);
  const [connectionStrength, setConnectionStrength] = useState(0);
  
  const wsRef = useRef(null);
  const reconnectTimeoutRef = useRef(null);
  const heartbeatRef = useRef(null);
  
  const { 
    autoReconnect = true, 
    heartbeatInterval = 30000,
    maxReconnectAttempts = 5 
  } = options;

  // Sacred connection ritual
  const establishConnection = useCallback(() => {
    try {
      const ws = new WebSocket(endpoint);
      wsRef.current = ws;
      
      ws.onopen = () => {
        setIsConnected(true);
        setConnectionStrength(100);
        console.log('🌌 Cosmic connection established');
        
        // Start heartbeat ritual
        heartbeatRef.current = setInterval(() => {
          if (ws.readyState === WebSocket.OPEN) {
            ws.send(JSON.stringify({ type: 'heartbeat' }));
          }
        }, heartbeatInterval);
      };
      
      ws.onmessage = (event) => {
        try {
          const cosmicMessage = JSON.parse(event.data);
          
          if (cosmicMessage.type === 'data') {
            setData(cosmicMessage.payload);
            setLastUpdate(new Date());
          } else if (cosmicMessage.type === 'heartbeat') {
            setConnectionStrength(prev => Math.min(100, prev + 5));
          }
        } catch (error) {
          console.error('Failed to decode cosmic message:', error);
        }
      };
      
      ws.onclose = () => {
        setIsConnected(false);
        setConnectionStrength(0);
        clearInterval(heartbeatRef.current);
        
        if (autoReconnect) {
          console.log('🔄 Attempting to restore cosmic connection...');
          reconnectTimeoutRef.current = setTimeout(() => {
            establishConnection();
          }, 3000);
        }
      };
      
      ws.onerror = (error) => {
        console.error('Cosmic disturbance detected:', error);
        setConnectionStrength(prev => Math.max(0, prev - 20));
      };
      
    } catch (error) {
      console.error('Failed to establish cosmic connection:', error);
    }
  }, [endpoint, autoReconnect, heartbeatInterval]);

  // Sacred transmission function
  const transmitToRealm = useCallback((message) => {
    if (wsRef.current?.readyState === WebSocket.OPEN) {
      wsRef.current.send(JSON.stringify(message));
      return true;
    }
    return false;
  }, []);

  // Cleanup ritual
  useEffect(() => {
    establishConnection();
    
    return () => {
      clearTimeout(reconnectTimeoutRef.current);
      clearInterval(heartbeatRef.current);
      if (wsRef.current) {
        wsRef.current.close();
      }
    };
  }, [establishConnection]);

  return {
    data,
    isConnected,
    lastUpdate,
    connectionStrength,
    transmitToRealm,
    reconnect: establishConnection
  };
}

// Usage in a Mystical Component
function CosmicDashboard() {
  const { 
    data: realtimeData, 
    isConnected, 
    connectionStrength,
    transmitToRealm 
  } = useCosmicRealtime('wss://api.cosmic-realm.com/realtime');
  
  const sendCosmicMessage = () => {
    const success = transmitToRealm({
      type: 'cosmic_event',
      payload: { 
        energy: Math.random() * 100,
        timestamp: Date.now() 
      }
    });
    
    if (success) {
      toast.success('Message sent to the cosmic realm! ✨');
    } else {
      toast.error('Failed to reach the cosmic realm 😔');
    }
  };

  return (
    <div className="cosmic-dashboard">
      <div className="connection-status">
        <div className={`connection-indicator ${isConnected ? 'connected' : 'disconnected'}`}>
          <div className="cosmic-pulse" />
        </div>
        <span>Connection Strength: {connectionStrength}%</span>
      </div>
      
      {realtimeData && (
        <div className="cosmic-data">
          <h3 className="gradient-text-large">Live Cosmic Data</h3>
          <pre className="cosmic-code">
            {JSON.stringify(realtimeData, null, 2)}
          </pre>
        </div>
      )}
      
      <Button 
        onClick={sendCosmicMessage}
        className="cosmic-button"
        disabled={!isConnected}
      >
        <Zap className="w-4 h-4 mr-2" />
        Send Cosmic Message
      </Button>
    </div>
  );
}
```

This advanced hook demonstrates:
- **Multiple useState hooks** for different aspects of state
- **useRef hooks** for persistent references that don't trigger re-renders
- **useCallback** for memoized functions that depend on props/state
- **useEffect** for lifecycle management and cleanup
- **Custom logic** that combines all these forces into a cohesive spell

The beauty lies in how these hooks work together harmoniously, each serving its sacred purpose while contributing to the greater cosmic whole! 🌟