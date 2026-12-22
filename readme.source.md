```aura width=860 height=340
<div style={{
  width: '100%', height: '100%', display: 'flex', flexDirection: 'column',
  fontFamily: 'Inter', overflow: 'hidden', borderRadius: 24,
  backgroundImage: 'linear-gradient(135deg, #FBFBFD 0%, #F5F6FA 55%, #EEF1F7 100%)',
  border: '1px solid rgba(0, 0, 0, 0.08)',
  boxShadow: '0 12px 32px rgba(0, 0, 0, 0.07)',
  padding: '40px 46px',
  justifyContent: 'space-between'
}}>
  <div style={{ display: 'flex', flexDirection: 'column' }}>
    <div style={{ display: 'flex', alignItems: 'baseline', gap: 12 }}>
      <div style={{ display: 'flex', fontSize: 32, fontWeight: 800, color: '#1D1D1F', letterSpacing: '-0.8px', lineHeight: 1 }}>
        {github?.user?.name || github?.user?.login || 'zeruann'}
      </div>
      <div style={{ display: 'flex', fontSize: 15, fontWeight: 500, color: '#8E8E93' }}>
        @{github?.user?.login || 'zeruann'}
      </div>
    </div>
    <div style={{ display: 'flex', width: 40, height: 4, borderRadius: 2, backgroundImage: 'linear-gradient(90deg, #007AFF, #AF52DE)', marginTop: 12 }} />
  </div>

  <div style={{ display: 'flex', flexDirection: 'column', gap: 14 }}>
    <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: '#8E8E93', textTransform: 'uppercase', letterSpacing: '1.2px' }}>
      Tech Stack
    </div>
    <div style={{ display: 'flex', width: '100%' }}>
      {[
        { name: 'React', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg' },
        { name: 'TypeScript', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg' },
        { name: 'JavaScript', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg' },
        { name: 'Node.js', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg' },
        { name: 'MongoDB', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mongodb/mongodb-original.svg' },
        { name: 'C#', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/csharp/csharp-original.svg' },
        { name: 'Python', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg' },
        { name: 'Figma', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/figma/figma-original.svg' },
        { name: 'HTML', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg' },
        { name: 'CSS', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg' }
      ].map(function(t) {
        return (
          <div key={t.name} style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', gap: 7, flex: 1 }}>
            <img src={t.icon} width={26} height={26} style={{ width: 26, height: 26, objectFit: 'contain' }} />
            <div style={{ display: 'flex', fontSize: 11, fontWeight: 500, color: '#3A3A3C' }}>{t.name}</div>
          </div>
        );
      })}
    </div>
  </div>

  <div style={{ display: 'flex', gap: 64, paddingTop: 20, borderTop: '1px solid rgba(0, 0, 0, 0.08)' }}>
    <div style={{ display: 'flex', flexDirection: 'column', flex: 1, gap: 9 }}>
      <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: '#8E8E93', textTransform: 'uppercase', letterSpacing: '1.2px' }}>
        Contact
      </div>
      <div style={{ display: 'flex', fontSize: 13 }}>
        <div style={{ display: 'flex', width: 56, color: '#8E8E93' }}>email</div>
        <div style={{ display: 'flex', color: '#1D1D1F' }}>carillo.hazelann14@gmail.com</div>
      </div>
      <div style={{ display: 'flex', fontSize: 13 }}>
        <div style={{ display: 'flex', width: 56, color: '#8E8E93' }}>github</div>
        <div style={{ display: 'flex', color: '#1D1D1F' }}>github.com/zeruann</div>
      </div>
      <div style={{ display: 'flex', fontSize: 13 }}>
        <div style={{ display: 'flex', width: 56, color: '#8E8E93' }}>portfolio</div>
        <div style={{ display: 'flex', color: '#8E8E93' }}>Coming soon</div>
      </div>
    </div>

    <div style={{ display: 'flex', flexDirection: 'column', flex: 1, gap: 9 }}>
      <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: '#8E8E93', textTransform: 'uppercase', letterSpacing: '1.2px' }}>
        GitHub Stats
      </div>
      <div style={{ display: 'flex', gap: 36 }}>
        <div style={{ display: 'flex', flexDirection: 'column', gap: 6 }}>
          <div style={{ display: 'flex', gap: 8 }}>
            <div style={{ display: 'flex', width: 68, color: '#8E8E93', fontSize: 13 }}>repos</div>
            <div style={{ display: 'flex', color: '#1D1D1F', fontWeight: 600, fontSize: 13 }}>{github?.stats?.totalRepos ?? 0}</div>
          </div>
          <div style={{ display: 'flex', gap: 8 }}>
            <div style={{ display: 'flex', width: 68, color: '#8E8E93', fontSize: 13 }}>stars</div>
            <div style={{ display: 'flex', color: '#1D1D1F', fontWeight: 600, fontSize: 13 }}>{github?.stats?.totalStars ?? 0}</div>
          </div>
        </div>
        <div style={{ display: 'flex', flexDirection: 'column', gap: 6 }}>
          <div style={{ display: 'flex', gap: 8 }}>
            <div style={{ display: 'flex', width: 64, color: '#8E8E93', fontSize: 13 }}>commits</div>
            <div style={{ display: 'flex', color: '#1D1D1F', fontWeight: 600, fontSize: 13 }}>{github?.stats?.totalCommits ?? 0}</div>
          </div>
          <div style={{ display: 'flex', gap: 8 }}>
            <div style={{ display: 'flex', width: 64, color: '#8E8E93', fontSize: 13 }}>followers</div>
            <div style={{ display: 'flex', color: '#1D1D1F', fontWeight: 600, fontSize: 13 }}>{github?.user?.followers ?? 0}</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
```
